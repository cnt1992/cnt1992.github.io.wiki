```javascript
// MSIE 6.0 or below
if( window.ActiveObject ){
  // MSIE 7+
  if( document.documentElement && typeof document.documentElement.style.maxHeight != 'undefined' ){
    // Safari3 & FF & Opera & Chrome & IE8
    if( typeof document.adoptNode != 'undefined' ){
      // MSIE 8   
    }
    // MSIE 7
  }
  return 'msie';
} else if( typeof window.opera != 'undefined' ){
  // Opera
  // 'Opera ' + window.opera.version;
  return 'opera';
} else if( typeof window.netscape != 'undefined' ){ // Mozilla
  // Firefox 2 +
  if( typeof window.Iterator != 'undefined' ){
    // Firefox 3 & Opera 9
    if( typeof document.styleSheetSets != 'undefined' ){
      // Firefox 3
    }
  }
  return 'mozilla';
} else if( typeof window.pageXOffset != 'undefined' ){ // Mozilla & Safari
  // Safari
  try {
    if( typeof window.AddSearchProvider != 'undefined' ){ // Firefox & Chrome
       return 'chrome';
    }
  } catch( e ){
    return 'safari';
  }
} else { // Unknown
  return 'unknown';
}

```