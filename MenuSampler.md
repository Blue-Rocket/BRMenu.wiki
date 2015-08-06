# MenuKit Sampler

MenuKit includes a [sample app][sampler] that demonstrates the core components
of MenuKit. It includes some sample menu data files that you can browse and add
items from to a fictional order.

Here's what the sample app home screen looks like:

![](images/home-screen.png)

# Menu browsing
# 
The **Sample Menus** section on the app's home screen lists several example
menus, which are loaded from [JSON data files][test-menus] included in the
project. Tapping on any menu will launch into the menu browsing UI, whose
display and validation logic is defined by the menu data:

![](images/ordering/menu-browsing.png)

# Ordering menu items

In the top-right of most screens you'll notice a **My Order** button. The number
shown in the button shows how many items have been added to the order. The
sample app manages a single order, and that order not persisted when the app
exits. To start a new order, kill the app and re-launch it.

As you browse the menus, you will be able to add items to the order. Then you
can tap on the **My Order** button to review the entire order:

![](images/ordering/order-review.png)

The **Review Order** screen has an **Edit** button on the top right that allows
order items to be duplicated or removed.

# UI Components

The **UI Components** section of the home screen showcases the various UI
components included in the `MenuKit/UI` framework. The **Style** button in the
top left launches a basic style editor for tweaking the color and font styles
used by the MenuKit UI components. The style editor affects the MenuKit default
style used throughout the app, so once style elements are changed those changes
are visible throughout the app:

![](images/style/style-editor.png)

The style editor has an **Export** button that generates a JSON file that
can be used in your own custom app:

![](images/style/style-export.png)


 [sampler]: https://github.com/Blue-Rocket/BRMenu/tree/master/MenuSampler
 [test-menus]: https://github.com/Blue-Rocket/BRMenu/tree/master/Menu/MenuTests/Resources/Menus

