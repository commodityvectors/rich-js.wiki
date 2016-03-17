## getProperty
Return a given value by a given path (Dot separated)

If the path does not exist, it returns `undefined`

Example:
```JS
var obj = {
    prop: {
        val: 1
    }
};

obj.getProperty('prop.val');
// 1
obj.getProperty('prop.val.unknow');
// undefined
obj.getProperty('prop');
// { val: 1 }
```