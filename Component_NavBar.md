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

