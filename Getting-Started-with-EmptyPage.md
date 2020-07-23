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

EmptyPage will automatically determine whether the data in the DataSource is empty after UICollectionView executes `reloadData()`, and then decide whether to display the empty view.

## Requirements:

- iOS 9.0+
- Swift 4.0+

EmptyPage 4.x is NOT fully compatible with version 3.x.

# Other

Future of EmptyPage

I want to keep EmptyPage lightweight. This framework will focus on solving the empty state management of the view. This doesn’t mean the framework can’t be improved. EmptyPage is far from perfect, so necessary and useful updates will be made to make it better.


