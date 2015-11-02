Overview
----------

Decorator plug-in is responsible for modifying the notification to provider better experience, such as design polishing, additional functionality and even Android Wear/Auto support.

Decorators from different developers may work in a pipeline to processing the notification one by one, ordered by "priority" attribute, which provide the hint for final ordering. (User will be allowed to re-order the decorators in settings in a future version)


Work Flow
-----------

Decorator is implemented by extending "NevoDecoratorService" class. It has two basic methods:

* **apply()** receives notification to be processed in its argument and applies modifications via various APIs on "StatusBarNotificationEvo" class.
* **onNotificationRemoved()** receives the event of notification removal. Nothing can be applied to the notification here. It's commonly used to keep internal state synchronized with notification visibility state.