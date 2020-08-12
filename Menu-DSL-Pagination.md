KotlinBukkitAPI provides an extension to Menu DSL to work with menus that needs Pagination.

On this documentation we will cover how use Pagination in the full potention.

## Basic

For starters, we will cover the basics used of the Pagination extension.

```kotlin
typealias ItemsAdapter<T> = MenuPlayer.(List<T>) -> List<T>

inline fun <T> MenuDSL.pagination(
        itemsProvider: ObservableCollection<T>, // a collection with items content
        nextPageSlot: SlotDSL, // a Slot that will be used to move to the next page
        previousPageSlot: SlotDSL, // a Slot that will be used to move to the previous page
        autoUpdateSwitchPageSlot: Boolean = true, // call `update` on nextPageSlot and previousPageSlot when move to other page.
        startLine: Int = 1, // the start line in the menu that will put the items
        endLine: Int = lines-1, // the end line for the pagination
        startSlot: Int = 1, // the start slot that will put the items
        endSlot: Int = 9, // the end slot for the pagination
        orientation: Orientation = Orientation.HORIZONTAL, // the items insersion orientation
        noinline itemsAdapterOnOpen: ItemsAdapter<T>? = null, // a apdater used when the pagination menu is open
        noinline itemsAdapterOnUpdate: ItemsAdapter<T>? = null, // a adapter used when the menu updates
        builder: MenuPaginationImpl<T>.() -> Unit // builder lambda
): MenuPaginationImpl<T>
```

We have a bunch of configuration available, you don't need to know all of it, we will cover here.

For demonstration, we will create a Menu that shows ALL Materials.

```kotlin
val myMenu = menu("Materials menu", 6, true) {

   val nextPage = slot(6, 9, item(Material.ARROW).displayName("Next page"))
   val previousPage = slot(6, 1, item(Material.ARROW).displayName("Previous page"))

   val page = pagination(
        itemsProvider = Material.values().toMutableList().asObservable(),
        nextPageSlot = nextPage,
        previousPageSlot = previousPage,
        startLine = 1
        endLine = 5
   ) {
     slot {
        onRender { material -> // a nullable item from your collection
           // null if case that this slot is not being used
           // this provided you with the power of add a custom item for let your menu pretty
           showingItem = item(material ?: Material.STAINED_GLASS_PANE)
        }
        onClick { material -> // a nullable item from your collection
           if(material != null) {
               player.msg("You click at the material: ${material.name}")
           }
        }
     }
   }
}
```

The events are a little different here because they receive the element of the collection that is using at that stage.

```kotlin
inline fun <T> MenuPagination<T>.slot(
        builder: PaginationSlotDSL<T>.() -> Unit
)

interface PaginationSlotDSL<T> {
   fun onPageChange(pageChange: MenuPlayerSlotPageChangeEvent<T>)
   fun onClick(click: MenuPlayerPageSlotInteractEvent<T>)
   fun onRender(render: MenuPlayerPageSlotRenderEvent<T>)
   fun onUpdate(update: MenuPlayerPageSlotUpdateEvent<T>)
}
```

Here is the result
Note: some Materials will get bug because there is not texture in the game.

![RESULT]()

