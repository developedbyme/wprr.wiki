# Display content from WordPress

## Listing all posts

This example loads an lists all posts

```
_renderMainElement() {
	let postItemMarkup = <Wprr.Link href={Wprr.sourceReference("loop/item", "permalink")}>
		{Wprr.text(Wprr.sourceReference("loop/item", "title"))}
		... insert ui here
	</Wprr.Link>;

	return <Wprr.DataLoader loadData={{"posts": "wprr/v1/range/post/default/preview"}}>
		<Wprr.Loop loop={Wprr.adjusts.markupLoop(Wprr.sourceProp("posts"), postItemMarkup, <div className="spacing standard" />)} />
	</Wprr.DataLoader>;
}
```
