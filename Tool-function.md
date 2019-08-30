### 功能函数:
千位符
1. 循环查找方式:
```
function formatNumber(value) { 
    value = value.toString();  
    if ( value.indexOf('.') > -1 ) {
    	return formatNumber(value.split('.')[0]) + '.' + value.split('.')[1];
    } else {
    	if (value.length <= 3) { 
	        return value; 
	    } else { 
	        return formatNumber(value.substr(0, value.length - 3)) + ',' + value.substr(value.length - 3); 
	    }
    }  
}
```
1. 正则方式:
```
"15000000".split("").reverse().join("").replace(/(\d{3})/g, "$1,").split("").reverse().join("");
"115000000".split("").reverse().join("").replace(/(\d{3})(?=[^$])/g, "$1,").split("").reverse().join("");
var str = '123123211312.333123'.replace(/(?=(?!^)(?:\d{3})+(?:\.|$))(\d{3}(\.\d+$)?)/g,',$1'); 
```
1. toLocaleString函数:
```
15000000..toLocaleString() //15,000,000"
15000000.12.toLocaleString() //"15,000,000.12"
```