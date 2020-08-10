Map Kit encapsulates Maps APIs for Google Maps and Huawei Maps, you can add maps based on these providers' data to your application. You can also use API calls to add markers, polygons, and overlays to a basic map, and to change the user's view of a particular map area. These objects provide additional information for map locations, and allow user interaction with the map. The API allows you to add these graphics to a map:
* Icons anchored to specific positions on the map (Markers).
* Sets of line segments (Polylines).
* Enclosed segments (Polygons).
* Bitmap graphics anchored to specific positions on the map (Ground Overlays).
* Sets of images which are displayed on top of the base map tiles (Tile Overlays).

## Audience

This documentation is designed for people familiar with [Android development](https://developer.android.com) and object-oriented programming concepts. You should also be familiar with [Google Maps](https://maps.google.com) or Huawei Maps from a user's point of view.

This conceptual documentation is designed to let you quickly start exploring and developing applications with the Map Kit. You may also wish to refer to the reference documentation for specific details of classes and methods.

## Accessibility

All of the Map Kit's built-in support for accessibility features are provided by each map providers.

For guidance on enhancing the accessibility of your Android app, refer to the [Android accessibility documentation](https://developer.android.com/guide/topics/ui/accessibility). In particular, it's good practice to add an announcement describing the map. To specify the text of the announcement, call [`setContentDescription()`](https://developer.android.com/reference/android/view/View.html#setContentDescription(java.lang.CharSequence)) on the view.
