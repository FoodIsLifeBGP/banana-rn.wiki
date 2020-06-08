## Intro
props as below
``` typescript
interface NavBarProps {
	backDestination?: string;
	showMenu?: boolean;
	showBackButton?: boolean;
	leftButton?: 'qrCode'|'back';
	showSelector?: boolean;
	position?: 'map'|'list';
	onMap?: () => any;
	onList?: () => any;
}
```

## usage example and preview

![Kapture 2020-04-25 at 23 52 09](https://user-images.githubusercontent.com/26619184/80300253-e9a08a00-874f-11ea-8b56-82b787139e85.gif)

```typescript
<SafeAreaView>
 <NavBar leftButton="back" />
 <NavBar leftButton="qrCode" />
 <NavBar
  showSelector={true}
  onList={() => { alert(' you clicked List!'); }}
  onMap={() => { alert('you clicked Map'); }}
  position="map"
 />
</SafeAreaView>
```

## related file

[component directory](https://github.com/FoodIsLifeBGP/banana-rn/tree/prealpha/main/src/elements/NavBar)

