## Intro
Here put some brief introduction for the component

## usage example and preview
[some gif] or [some screenshot]

```typescript
//some code example there, it should be a complete case including all the variables used in your case, like:
const [ image, setImage ] = useState({} as ImageInfo);
	return (
		<KeyboardAvoidingView style={styles.outerContainer} behavior="padding">
			<FormImageInput
				label="Business License Verification"
				value={image}
				setValue={setImage}
				status={image?.uri ? 'success' : 'none'}
				shape="circular"
			/>
		</KeyboardAvoidingView>
	);
```
## related file
here to attach a link to the component file on Github, like the example for Button Component:

[component directory](https://github.com/FoodIsLifeBGP/banana-rn/tree/master/src/elements/Button)