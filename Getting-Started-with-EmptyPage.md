> EmptyPage is a powerful pure Swift library for managing empty state switching of view data sources. It provides you with the opportunity to use pure Swift alternatives in your next application.

## Features

- [x] Support UICollectionView & UITableView by default managers
- [x] Support UIView by custom managers
- [x] Support any form of custom view
- [x] Support global configuration view manager
- [x] Provide pre-made templates

## Enjoy EmptyPage

The simplest use case is to use the extension of UICollectionView to bind an empty state view:

```swift
let emptyView = CustomEmptyView()
collectionView.ep.set(emptyView: emptyView)
``` 