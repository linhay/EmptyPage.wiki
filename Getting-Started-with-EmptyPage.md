> EmptyPage is a powerful pure Swift library for managing empty state switching of view data sources. It provides you with the opportunity to use pure Swift alternatives in your next application.

## Features

- [x] Support UICollectionView & UITableView by default managers
- [x] Support UIView by custom managers
- [x] Support any form of custom view
- [x] Support global configuration view manager
- [x] Provide pre-made templates
- [x] Provide managers with state management

## Enjoy EmptyPage

The simplest use case is to use the extension of UICollectionView to bind an empty state view:

```swift
let emptyView = CustomEmptyView()
collectionView.ep.set(emptyView: emptyView)
``` 

EmptyPage will automatically determine whether the data in the DataSource is empty after UICollectionView executes `reloadData()`, and then decide whether to display the empty view.

## A More Advanced Example

Use pre-made templates to easily complete the configuration and binding of empty state pages:


## Next Steps
We prepared a [wiki page](https://github.com/linhay/EmptyPage/wiki). You can find tons of useful things there.

- [Installation Guide](https://github.com/linhay/EmptyPage/wiki/Installation-Guide) - Follow it to integrate Kingfisher into your project.
- [Cheat Sheet](https://github.com/linhay/EmptyPage/wiki/Cheat-Sheet) - Curious about what EmptyPage could do and how would it look like when used in your project? See this page for useful code snippets. If you are already familiar with Kingfisher, you could also learn new tricks to improve the way you use EmptyPage!
- API Reference - Lastly, please remember to read the full whenever you may need a more detailed reference.


## Requirements:

- iOS 9.0+
- Swift 4.0+

EmptyPage 4.x is NOT fully compatible with version 3.x.

## Other

### Future of EmptyPage

I want to keep EmptyPage lightweight. This framework will focus on solving the empty state management of the view. This doesn’t mean the framework can’t be improved. EmptyPage is far from perfect, so necessary and useful updates will be made to make it better.

### Developments and Tests

Any contributing and pull requests are warmly welcome. However, before you plan to implement some features or try to fix an uncertain issue, it is recommended to open a discussion first. It would be appreciated if your pull requests could build and with all tests green. :)

