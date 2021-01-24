### 创建状态集合:

```swift
public struct EmptyPageState: OptionSet, Hashable {

    public let rawValue: Int

    public init(rawValue: Int) {
        self.rawValue = rawValue
    }

    public static let normal    = EmptyPageState(rawValue: 1)
    public static let loading   = EmptyPageState(rawValue: 2)
    public static let noNetwork = EmptyPageState(rawValue: 3)
}
```

### 创建 CollectionView 对应的 Manager

```swift
class CollectionEmptyStateManager: EmptyPageCollectionStateManager<EmptyPageState> {

}
```

### 暴露API

```swift
extension EmptyPage where Base: UICollectionView {
    
    private var emptyPageManager: CollectionEmptyStateManager {
        if let manager = base.ep.manager as? CollectionEmptyStateManager {
            return manager
        } else {
            let manager = CollectionEmptyStateManager(state: .normal)
            manager.set(target: base)
            base.ep.set(manager: manager)
            return manager
        }
    }

    func set(emptyView: UIView?, for state: EmptyPageState) {
        emptyPageManager.set(emptyView: emptyView, for: state)
    }

    func set(canScroll: Bool, for state: EmptyPageState) {
        emptyPageManager.scrollableStore[state] = canScroll
    }

    func change(state: EmptyPageState) {
        emptyPageManager.set(state: state)
    }
    
}
```

### 外界设置不同状态下空白页视图

```swift
/// 数据加载前
collectionView.ep.set(emptyView: UIView(), for: .loading)
/// 数据加载完
collectionView.ep.set(emptyView: UIView(), for: .normal)
/// 无网络时
collectionView.ep.set(emptyView: UIView(), for: .noNetwork)
```

### 外界进行状态绑定在合适的时机上

```swift
/// 数据加载前
collectionView.ep.change(state: .loading)
/// 数据加载完
collectionView.ep.change(state: .normal)
/// 无网络时
collectionView.ep.change(state: .noNetwork)
```