## Align
*A customizable lightweight css library for bootstrap-style site layouts.*

### Variables
```
	--text-color-light: #444;			// Secondary text color
	--text-color-dark: #222;			// Primary text color

	--link-color-disabled: #555;			// Enabled link color
	--link-color-enabled: #3c86e6;			// Disabled link color

	--color-highlight: #69aaff;			// Highlight color
	--color-highlight-transparent: #3c86e638;	// Highlight color, but somewhat transparent

	--background-light: #fff;			// Primary background color
	--background-dark: #f4f4f4;			// Secondary background color

	--border-light: 1px solid #ddd;			// Secondary border color
	--border-dark: 1px solid #aaa;			// Primary border color
	--border-radius:  5px;				// Border edge rounding value

	--padding-none: 0px;	// Padding properties
	--padding-min: 5px;
	--padding-med: 10px;
	--padding-max: 15px;

	--margin-none:  0px;	// Margin properties
	--margin-min:  5px;
	--margin-med: 10px;
	--margin-max:  15px;

	--font-sans-serif: sans-serif;		// Default sans-serif font
	--font-serif: serif;			// Default serif font (currently unused)

	--shadow-small: 1px 4px 6px 0 #0001;	// Preset for drop shadows
```

### Classes

- `horizontal`		Align items inside this container horizontally
- `vertical`		Align items inside this container vertically
- `stretch`		Allow item to expand as much as possible within the parent element.
- `shrink`		Allow item to shrink as much as possible when squashed.
---
- `gizmo`		Adds margin and padding as well as a rounded edge.
- `shadowed`		Adds a shadow.
- `inline`		Makes the element have no padding and elements within it have no margin or border radius.
---
- `divide`		Adds lines between the element's immediate children.
- `center`		Centers the element's immediate children.
---
- `mwidth-min`		Defines the max width of the element between a range of approx, 40-60em.
- `mwidth-med`
- `mwidth-max`
---
- `padding-none`	Defines the padding of the element between a range of 0-15px.
- `padding-min`
- `padding-med`
- `padding-max`
---
- `margin-none`		Defines the margin of the element between a range of 0-15px.
- `margin-min`
- `margin-med`
- `margin-max`
- `margin-auto`		*This doubles as a way to center the element, but it causes the element to shrink to the smallest possible size*
---
- `invert-when-light`		Apply an invert filter to the element when the user is using the light theme.
- `invert-when-dark`		Apply an invert filter to the element when the user is using the dark theme.

### Element-Specific Classes
- `brand` *(Only works in `<nav>`)* Enlarges text, for use in a navbar's title.