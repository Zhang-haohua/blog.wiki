功能函数:
1.千位符:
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