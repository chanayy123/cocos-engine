# Cocos Creator 节点系统架构详解

本文档详细梳理 Cocos Creator 引擎从节点树数据组织、逻辑更新到渲染的完整脉络。

## 目录
1. [节点树数据组织](#1-节点树数据组织)
2. [节点激活与生命周期](#2-节点激活与生命周期)
3. [逻辑更新流程](#3-逻辑更新流程)
4. [变换系统](#4-变换系统)
5. [渲染流程](#5-渲染流程)
6. [完整帧循环](#6-完整帧循环)

---

## 1. 节点树数据组织

### 1.1 核心类层次结构

```
CCObject (基础对象类)
  └── Node (节点类)
       ├── Scene (场景类)
       └── 各种节点实例
```

### 1.2 Node 节点数据结构

**位置**: `cocos/scene-graph/node.ts`

#### 核心数据成员

```typescript
// 层级关系
protected _parent: Node | null         // 父节点
protected _children: Node[]            // 子节点数组

// 组件系统
protected _components: Component[]     // 节点上挂载的组件列表

// 激活状态
protected _active: boolean             // 节点自身激活状态
protected _activeInHierarchy: boolean  // 在场景层级中的激活状态

// 场景引用
protected _scene: Scene                // 所属场景

// 变换数据（本地坐标系）
protected _lpos: Vec3                  // 本地位置
protected _lrot: Quat                  // 本地旋转（四元数）
protected _lscale: Vec3                // 本地缩放
protected _euler: Vec3                 // 本地旋转（欧拉角）

// 变换数据（世界坐标系）
protected _pos: Vec3                   // 世界位置
protected _rot: Quat                   // 世界旋转
protected _scale: Vec3                 // 世界缩放
protected _mat: Mat4                   // 世界变换矩阵

// 变换标记
protected _dirtyFlags: TransformBit    // 变换脏标记
protected _eulerDirty: boolean         // 欧拉角脏标记

// 其他属性
protected _layer: Layers.Enum          // 渲染层级
protected _mobility: MobilityMode      // 移动性模式
```

### 1.3 Scene 场景

**位置**: `cocos/scene-graph/scene.ts`

```typescript
export class Scene extends Node {
    // 渲染场景
    protected _renderScene: RenderScene | null
    
    // 场景级别的渲染设置
    public _globals: SceneGlobals
    
    // 资源自动释放标记
    public autoReleaseAssets: boolean
}
```

**特性**:
- Scene 是 Node 的子类，是节点树的根节点
- 每个 Scene 关联一个 RenderScene (渲染层场景)
- Scene 的 `_updateScene()` 方法将 `_scene` 指向自身

### 1.4 层级关系管理

#### 设置父节点
```typescript
node.setParent(parentNode, keepWorldTransform)
```

**流程**:
1. 可选：保持世界变换不变
2. 从旧父节点的 `_children` 数组中移除
3. 添加到新父节点的 `_children` 数组
4. 更新 `_siblingIndex` (兄弟索引)
5. 触发 `PARENT_CHANGED` 事件
6. 调用 `_onHierarchyChanged()` 更新层级

---

## 2. 节点激活与生命周期

### 2.1 NodeActivator (节点激活器)

**位置**: `cocos/scene-graph/node-activator.ts`

负责管理节点和组件的激活/停用操作。

#### 核心方法

```typescript
export default class NodeActivator {
    // 激活/停用节点
    public activateNode(node, active)
    
    // 激活组件
    public activateComp(comp, preloadInvoker?, onLoadInvoker?, onEnableInvoker?)
    
    // 销毁组件
    public destroyComp(comp)
}
```

#### 节点激活流程 (activateNode)

**激活节点时**:
```
1. 获取激活任务 (activateTasksPool.get())
   - preload: UnsortedInvoker  (预加载)
   - onLoad: OneOffInvoker     (加载)
   - onEnable: OneOffInvoker   (启用)

2. 递归激活节点树 (_activateNodeRecursively)
   a. 设置 node._activeInHierarchy = true
   b. 对每个组件调用 activateComp()
   c. 递归处理所有 active 的子节点
   d. 调用 node._onPostActivated(true)

3. 按顺序执行生命周期回调
   - task.preload.invoke()   → 调用 __preload()
   - task.onLoad.invoke()    → 调用 onLoad()
   - task.onEnable.invoke()  → 调用 onEnable()

4. 回收任务对象到对象池
```

**停用节点时**:
```
1. 递归停用节点树 (_deactivateNodeRecursively)
   a. 设置 Deactivating 标记
   b. 设置 node._activeInHierarchy = false
   c. 对启用的组件调用 disableComp()
   d. 递归处理所有激活的子节点
   e. 调用 node._onPostActivated(false)
   f. 清除 Deactivating 标记

2. 从激活任务队列中移除无效组件 (cancelInactive)
```

### 2.2 组件生命周期

#### 组件激活 (activateComp)

```
1. __preload()  - 预加载（仅一次）
   ↓
2. onLoad()     - 加载（仅一次）
   ↓
3. onEnable()   - 启用（可多次）
   ↓
4. 注册到 ComponentScheduler
```

#### 组件标记位
```typescript
IsPreloadStarted    // __preload 已开始
IsOnLoadStarted     // onLoad 已开始
IsOnLoadCalled      // onLoad 已调用
IsOnEnableCalled    // onEnable 已调用
```

---

## 3. 逻辑更新流程

### 3.1 ComponentScheduler (组件调度器)

**位置**: `cocos/scene-graph/component-scheduler.ts`

负责调度组件的生命周期方法和更新回调。

#### 核心数据结构

```typescript
export class ComponentScheduler {
    public startInvoker: OneOffInvoker       // start 调度器
    public updateInvoker: ReusableInvoker    // update 调度器
    public lateUpdateInvoker: ReusableInvoker // lateUpdate 调度器
    
    private _deferredComps: Component[]      // 延迟调度的组件
    private _updating: boolean               // 是否正在更新
}
```

#### 调度器类型

**OneOffInvoker** (一次性调度器):
- 用于 `onLoad` 和 `start`
- 收集后排序，执行一次后清空

**ReusableInvoker** (可复用调度器):
- 用于 `update` 和 `lateUpdate`
- 维持有序列表，每帧执行

#### 执行顺序控制

组件通过 `_executionOrder` 属性控制执行顺序:
```
负数组件 (order < 0)  → 优先执行
零值组件 (order = 0)   → 正常执行
正数组件 (order > 0)   → 延后执行
```

### 3.2 组件更新方法

#### start() - 首次更新前调用
```typescript
public startPhase() {
    this._updating = true
    this.startInvoker.invoke()  // 执行所有待 start 的组件
    this._startForNewComps()    // 处理 start 期间新激活的组件
}
```

#### update(dt) - 每帧更新
```typescript
public updatePhase(dt: number) {
    this.updateInvoker.invoke(dt)  // 执行所有 update 组件
}
```

#### lateUpdate(dt) - 延迟更新
```typescript
public lateUpdatePhase(dt: number) {
    this.lateUpdateInvoker.invoke(dt)  // 执行所有 lateUpdate 组件
    this._updating = false
    this._startForNewComps()  // 处理 update/lateUpdate 期间新激活的组件
}
```

### 3.3 组件启用/禁用

#### enableComp - 启用组件
```typescript
1. 如果有 onEnable() 方法，执行回调
2. 调用 _onEnabled(comp)
   - 恢复 Scheduler 调度
   - 设置 IsOnEnableCalled 标记
   - 将组件添加到 start/update/lateUpdate 调度器
```

#### disableComp - 禁用组件
```typescript
1. 如果有 onDisable() 方法，执行回调
2. 调用 _onDisabled(comp)
   - 暂停 Scheduler 调度
   - 清除 IsOnEnableCalled 标记
   - 从 start/update/lateUpdate 调度器移除
```

---

## 4. 变换系统

### 4.1 变换数据

Node 维护两套变换数据:
- **本地变换**: `_lpos`, `_lrot`, `_lscale` (相对父节点)
- **世界变换**: `_pos`, `_rot`, `_scale`, `_mat` (世界坐标)

### 4.2 变换脏标记 (TransformBit)

```typescript
enum TransformBit {
    NONE = 0,
    POSITION = (1 << 0),  // 位置改变
    ROTATION = (1 << 1),  // 旋转改变
    SCALE = (1 << 2),     // 缩放改变
    RS = ROTATION | SCALE, // 旋转或缩放改变
    TRS = POSITION | ROTATION | SCALE  // 全部改变
}
```

### 4.3 变换失效传播 (invalidateChildren)

当节点变换发生改变时:

```typescript
public invalidateChildren(dirtyBit: TransformBit) {
    // 使用栈迭代（非递归）避免栈溢出
    dirtyNodes[0] = this
    
    while (i >= 0) {
        cur = dirtyNodes[i--]
        
        // 设置脏标记
        cur._dirtyFlags |= dirtyBit
        cur.hasChangedFlags |= dirtyBit
        
        // 触发事件
        cur.emit(ANCESTOR_TRANSFORM_CHANGED, dirtyBit)
        
        // 将所有子节点压栈
        for (child of cur._children) {
            dirtyNodes[++i] = child
        }
    }
}
```

**特点**:
- 非递归实现，避免深层次节点树导致的栈溢出
- 只标记脏，不立即更新
- 懒更新策略：直到需要时才计算

### 4.4 变换更新 (updateWorldTransform)

```typescript
public updateWorldTransform() {
    if (!this._dirtyFlags) return  // 无脏标记，跳过
    
    // 阶段1: 向上遍历，收集需要更新的节点
    while (cur && cur._dirtyFlags) {
        dirtyNodes[i++] = cur
        cur = cur._parent
    }
    
    // 阶段2: 从上往下更新世界变换
    while (i) {
        child = dirtyNodes[--i]
        
        if (有父节点) {
            // 计算世界变换 = 父变换 * 本地变换
            if (dirtyBits & POSITION) {
                Vec3.transformMat4(child._pos, child._lpos, parent._mat)
            }
            if (dirtyBits & RS) {
                Mat4.fromRTS(child._mat, child._lrot, child._lpos, child._lscale)
                Mat4.multiply(child._mat, parent._mat, child._mat)
                Quat.multiply(child._rot, parent._rot, child._lrot)
                // 从矩阵提取缩放
                child._scale = extractScale(child._mat, child._rot)
            }
        } else {
            // 根节点：世界变换 = 本地变换
            Vec3.copy(child._pos, child._lpos)
            Quat.copy(child._rot, child._lrot)
            Vec3.copy(child._scale, child._lscale)
        }
        
        child._dirtyFlags = NONE  // 清除脏标记
    }
}
```

**特点**:
- 懒更新：仅在访问世界属性时才更新
- 从根到叶的更新顺序，确保父节点先更新
- 变换矩阵缓存复用

---

## 5. 渲染流程

### 5.1 渲染场景 (RenderScene)

**位置**: `cocos/render-scene/core/render-scene.ts`

```typescript
export class RenderScene {
    private _root: Root                    // 渲染根节点
    private _cameras: Camera[]             // 相机列表
    private _models: Model[]               // 模型列表
    private _batches: DrawBatch2D[]        // 2D 批次列表
    private _directionalLights: DirectionalLight[]  // 方向光
    private _sphereLights: SphereLight[]   // 球形光
    private _spotLights: SpotLight[]       // 聚光灯
    private _mainLight: DirectionalLight | null  // 主光源
}
```

**职责**:
- 管理渲染对象（相机、模型、光源）
- 提供渲染数据给渲染管线

### 5.2 Root 渲染根

**位置**: `cocos/root.ts`

```typescript
export class Root {
    private _device: Device                 // GFX 设备
    private _pipeline: PipelineRuntime      // 渲染管线
    private _scenes: RenderScene[]          // 渲染场景列表
    private _windows: RenderWindow[]        // 渲染窗口列表
    private _batcher: Batcher2D             // 2D 批处理器
    private _cameraList: Camera[]           // 相机列表
}
```

### 5.3 帧渲染 (frameMove)

**位置**: `cocos/root.ts:462`

```typescript
public frameMove(deltaTime: number) {
    // 1. 更新帧统计
    ++this._frameCount
    this._cumulativeTime += deltaTime
    this._fpsTime += deltaTime
    
    // 2. 清理上一帧的批次数据
    for (let scene of this._scenes) {
        scene.removeBatches()
    }
    
    // 3. 收集所有相机
    const cameraList = this._cameraList
    cameraList.length = 0
    for (let window of this._windows) {
        window.extractRenderCameras(cameraList)
    }
    
    if (cameraList.length > 0) {
        // 4. 获取渲染设备
        this._device.acquire([deviceManager.swapchain])
        
        // 5. 更新批处理器
        if (this._batcher) {
            this._batcher.update()
            this._batcher.uploadBuffers()
        }
        
        // 6. 更新所有渲染场景
        const stamp = director.getTotalFrames()
        for (let scene of this._scenes) {
            scene.update(stamp)
        }
        
        // 7. 提交前事件
        director.emit(Director.EVENT_BEFORE_COMMIT)
        
        // 8. 相机排序（按优先级）
        cameraList.sort((a, b) => a.priority - b.priority)
        
        // 9. 更新几何渲染器
        for (let camera of cameraList) {
            camera.geometryRenderer?.update()
        }
        
        // 10. 渲染前事件
        director.emit(Director.EVENT_BEFORE_RENDER)
        
        // 11. 执行渲染管线
        this._pipeline.render(cameraList)
        
        // 12. 提交渲染结果
        this._device.present()
    }
    
    // 13. 重置批处理器
    if (this._batcher) {
        this._batcher.reset()
    }
}
```

---

## 6. 完整帧循环

### 6.1 Director 主循环

**位置**: `cocos/game/director.ts:688`

```typescript
public tick(dt: number) {
    if (!this._invalid) {
        // ============= 帧开始 =============
        this.emit(Director.EVENT_BEGIN_FRAME)
        
        // 分发输入事件
        if (!EDITOR || GAME_VIEW) {
            input._frameDispatchEvents()
        }
        
        if (!this._paused) {
            // ========= 逻辑更新阶段 =========
            this.emit(Director.EVENT_BEFORE_UPDATE)
            
            // 1. Start Phase - 首次更新
            this._compScheduler.startPhase()
            
            // 2. Update Phase - 每帧更新
            this._compScheduler.updatePhase(dt)
            
            // 3. Systems Update - 系统更新（物理、动画等）
            for (let system of this._systems) {
                system.update(dt)
            }
            
            // 4. Late Update Phase - 延迟更新
            this._compScheduler.lateUpdatePhase(dt)
            
            this.emit(Director.EVENT_AFTER_UPDATE)
            
            // 5. 延迟销毁对象
            CCObject._deferredDestroy()
            
            // 6. Systems Post Update - 系统后处理
            for (let system of this._systems) {
                system.postUpdate(dt)
            }
        }
        
        // ========= 渲染阶段 =========
        this.emit(Director.EVENT_BEFORE_DRAW)
        
        // 7. 更新所有脏渲染器
        uiRendererManager.updateAllDirtyRenderers()
        
        // 8. 渲染帧移动（核心渲染流程）
        this._root!.frameMove(dt)
        
        this.emit(Director.EVENT_AFTER_DRAW)
        
        // ========= 帧清理 =========
        // 9. 重置节点变换标记
        Node.resetHasChangedFlags()
        Node.clearNodeArray()
        
        // 10. 容器管理器更新
        containerManager.update(dt)
        
        // ============= 帧结束 =============
        this.emit(Director.EVENT_END_FRAME)
        this._totalFrames++
    }
}
```

### 6.2 完整数据流

```
                        游戏循环 (Game Loop)
                              ↓
                    ┌──────────────────────┐
                    │  Director.tick(dt)   │
                    └──────────────────────┘
                              ↓
        ┌─────────────────────┼─────────────────────┐
        ↓                     ↓                     ↓
  ┌──────────┐      ┌──────────────┐      ┌─────────────┐
  │ 输入事件  │      │   逻辑更新    │      │   渲染流程   │
  └──────────┘      └──────────────┘      └─────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        ↓                  ↓                  ↓
   ┌─────────┐      ┌───────────┐      ┌──────────────┐
   │ start() │      │ update()  │      │ lateUpdate() │
   └─────────┘      └───────────┘      └──────────────┘
        │                  │                   │
        └──────────────────┴───────────────────┘
                           ↓
              ┌─────────────────────────┐
              │ 组件修改节点变换/状态      │
              └─────────────────────────┘
                           ↓
              ┌─────────────────────────┐
              │ invalidateChildren()    │ 
              │  (标记变换脏)            │
              └─────────────────────────┘
                           ↓
              ┌─────────────────────────┐
              │  updateWorldTransform() │
              │  (懒更新策略，按需计算)   │
              └─────────────────────────┘
                           ↓
              ┌─────────────────────────┐
              │ 渲染组件收集渲染数据       │
              │ (Model, Camera等)       │
              └─────────────────────────┘
                           ↓
              ┌─────────────────────────┐
              │    Root.frameMove()     │
              └─────────────────────────┘
                           ↓
        ┌──────────────────┼──────────────────┐
        ↓                  ↓                  ↓
  ┌──────────┐      ┌────────────┐      ┌──────────┐
  │更新批处理器│      │更新渲染场景 │      │ 执行管线  │
  └──────────┘      └────────────┘      └──────────┘
                                              ↓
                                    ┌──────────────────┐
                                    │  GPU渲染 & 呈现  │
                                    └──────────────────┘
```

### 6.3 关键时间节点与事件

```typescript
// 帧开始
Director.EVENT_BEGIN_FRAME
    → input._frameDispatchEvents()  // 输入事件

// 逻辑更新前
Director.EVENT_BEFORE_UPDATE
    → _compScheduler.startPhase()   // start()
    → _compScheduler.updatePhase()  // update()
    → systems.update()              // 物理、动画等
    → _compScheduler.lateUpdatePhase() // lateUpdate()

// 逻辑更新后  
Director.EVENT_AFTER_UPDATE
    → CCObject._deferredDestroy()   // 延迟销毁
    → systems.postUpdate()          // 系统后处理

// 渲染前
Director.EVENT_BEFORE_DRAW
    → uiRendererManager.updateAllDirtyRenderers()

// 提交前
Director.EVENT_BEFORE_COMMIT
    → cameraList.sort()             // 相机排序

// 渲染前
Director.EVENT_BEFORE_RENDER
    → pipeline.render()             // 执行渲染管线

// 渲染后
Director.EVENT_AFTER_DRAW

// 帧结束
Director.EVENT_END_FRAME
    → Node.resetHasChangedFlags()   // 清理节点标记
    → containerManager.update()      // 容器更新
```

---

## 7. 核心设计模式

### 7.1 对象池模式
- `activateTasksPool`: 激活任务对象池
- `_modelPools`: 模型对象池
- `_cameraPool`: 相机对象池
- `_lightPools`: 光源对象池

### 7.2 观察者模式
- Node 的事件系统 (`EventTarget`)
- Director 的全局事件
- 各种生命周期回调

### 7.3 组合模式
- Node 的树形结构
- 父子节点关系管理

### 7.4 策略模式
- 不同的调度器 (`OneOffInvoker`, `ReusableInvoker`)
- 不同的渲染管线 (`RenderPipeline`, `CustomPipeline`)

### 7.5 懒加载模式
- 变换矩阵的懒更新
- 世界坐标的按需计算

### 7.6 脏标记模式
- `_dirtyFlags` 变换脏标记
- `hasChangedFlags` 变化标记
- 最小化不必要的计算

---

## 8. 性能优化要点

### 8.1 变换系统
- ✅ 懒更新策略：只在需要时计算世界变换
- ✅ 脏标记传播：高效的子树失效
- ✅ 迭代替代递归：避免深层节点树栈溢出
- ✅ 矩阵缓存：复用计算结果

### 8.2 组件调度
- ✅ 执行顺序优化：减少组件间依赖
- ✅ 有序列表维护：避免每帧排序
- ✅ 批量调用：减少函数调用开销

### 8.3 渲染系统
- ✅ 批处理：2D UI 批次合并
- ✅ 视锥剔除：仅渲染可见对象
- ✅ 对象池：减少 GC 压力
- ✅ LOD：距离相关的细节层次

### 8.4 内存管理
- ✅ 对象池复用：避免频繁创建销毁
- ✅ 延迟销毁：统一管理对象生命周期
- ✅ 引用计数：资源自动释放

---

## 9. 总结

Cocos Creator 节点系统的核心设计思想：

1. **分层架构**: 逻辑层（Node/Component）与渲染层（RenderScene/Model）分离
2. **懒计算**: 变换系统采用脏标记和懒更新，最小化计算
3. **批量处理**: 组件生命周期批量调度，渲染批次合并
4. **对象池**: 频繁创建销毁的对象使用对象池管理
5. **事件驱动**: 基于事件的松耦合设计
6. **可扩展**: 组件系统和自定义渲染管线支持

整个系统从数据组织到渲染呈现，形成了一个高效、灵活的游戏引擎架构。
