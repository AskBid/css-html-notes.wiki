you first work on the container, it is where most properties go to, it can then be overwritten in the items.
```html
<div class='delegations_container'>
    <div class='tabs_container'></div>
    <div class='histo_container'></div>
</div>
```
```css
.delegations_container {
	border: 1px solid;
	width: 400px;
	min-height: 300px;
	display: flex;
	flex-wrap: wrap; /* without wrap the items will move horizzontally as the common direction is row */
}

.tabs_container {
	border: 1px solid;
	width: 400px;
}

.histo_container {
	border: 1px solid;
	width: 400px;
}
```

different type of allignements:
```css
justify-content: flex-start;   /* the alignment of the all content in the main flex direction */
align-items: flex-start;       /* the alignment of the every item in the cross flex direction */
align-content: flex-start;     /* the alignment of the all content in multiline compared to container */
```
