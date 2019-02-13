编译发布版本时遇到“Expected Point, got u” 这个问题，跟踪代码发现 bitcoinjs-lib-zcash 中使用了 typeforce。
```
TfTypeError {message: "Expected Point, got u", __type: ƒ, __value: u, __valueTypeName: "u", stack: "Error: Expected Point, got u↵    at typeforce (/Us…urces/app.asar/app/dist/renderer.prod.js:1:45223)"}
```
## bitcoinjs-lib 说明  
> **NOTE:** When uglifying the javascript, you must exclude the following variable names from being mangled: Array, BigInteger, Boolean, Buffer, ECPair, Function, Number, Point and Script. This is because of the function-name-duck-typing used in typeforce. Example:

```
uglifyjs ... --mangle --reserved 'Array,BigInteger,Boolean,Buffer,ECPair,Function,Number,Point'
```

## 修改 webpack 配置

```
new UglifyJSPlugin({
	...
	uglifyOptions: {
	  mangle: {
	    reserved: ['Array','BigInteger','Boolean','Buffer','ECPair','Function','Number','Point']
	  }
	}
	}),
```