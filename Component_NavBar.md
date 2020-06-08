##### usage
![Kapture 2020-04-25 at 23 52 09](https://user-images.githubusercontent.com/26619184/80300253-e9a08a00-874f-11ea-8b56-82b787139e85.gif)

- The usage example of NavBar and snapshot

``` typescript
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
