# useScreen
useScreen is how you initialize your React component as a *dynamic component* and allow yourself to easily change out views.
Returns a JSX Element based on the current screen size.



### Implementation
This function loops, in order from top to bottom, through all of the views that were provided and returns whichever one matches the query __first__.
If a view has it's breakpoint set to `true`, that view will always be returned once it's reached in the loop.
You can set a default view, if all other breakpoints don't match the viewport, by setting a `useView(true, JSX.Element)` view at the end of the list.

**Usage**
```javascript
return useScreen(
     QueryMode.MOBILE_FIRST
     useView("100px", JSX.Element),
     useView("500px", JSX.Element),
     useView("1000px", JSX.Element),
     useView(true, JSX.Element), // This view will be returned if any of the others aren't
);
```
> **param** - `mode` | The QueryMode to use when deciding which view to show.

> **param** - `mappings` | Array of view mappings to compare against. Mappings are compared in the order they are provided.

> **returns** - A JSX Element.

> **throws**- `NoViewFoundError` | If no views were matched.