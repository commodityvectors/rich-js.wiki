## groupBy
Groups array of elements by a given property
```JS
var a = [{label: 'L', type: 'b'}, {label: 'K', type: 'c'}, {label: 'J', type: 'b'}];
a.groupBy('type');
/*

{
    b: [{label: 'L', type: 'b'}, {label: 'J', type: 'b'}],
    c: [{label: 'K', type: 'c'}]
}

*/
```

## sample
Return a random element from Array

Example:
```JS
var a = [1, 2, 3];
a.sample();
// 1, 2 or 3
```