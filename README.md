# Delitti denunciati per provincia, 2025 - Radar QN

Dashboard: https://cosimofire.github.io/reati-province/reati/

Fonti Istat: delitti denunciati (73_67, aggiornamento 30/11/2026) e popolazione residente al 1° gennaio 2025 (22_289, aggiornamento 31/03/2026). Confini amministrativi Istat 2025; Sardegna: confini 2001.

Sardegna: residenti ricalcolati sommando i comuni nelle quattro province del 2001.

## Codice per il CMS

```html
<iframe src="https://cosimofire.github.io/reati-province/reati/" width="100%" height="2100" frameborder="0" scrolling="no" title="Delitti denunciati nelle province italiane, 2025"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var O="https://cosimofire.github.io";var MQ=window.matchMedia("(prefers-color-scheme:dark)");function frames(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(f){return(f.getAttribute("src")||"").indexOf(O+"/")===0;});}function theme(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:(MQ.matches?"dark":"light");}function bgOf(el){for(;el&&el.nodeType===1;el=el.parentElement){var c=getComputedStyle(el).backgroundColor;if(c&&c !=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(c))return c;}return null;}function send(f){try{f.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:theme(),bg:bgOf(f.parentElement)},O);}catch(e){}}function sendAll(){frames().forEach(send);}window.addEventListener("message",function(e){if(e.origin !==O)return;var d=e.data;if(!d||d.sentinel !=="radar-qn"||d.type !=="height")return;frames().forEach(function(f){if(f.contentWindow !==e.source)return;var h=Math.ceil(+d.height);if(h > 0&&20000 > h)f.style.height=h+"px";send(f);});});new MutationObserver(function(){sendAll();setTimeout(sendAll,400);}).observe(document.documentElement,{attributes:true,attributeFilter:["data-theme"]});if(MQ.addEventListener)MQ.addEventListener("change",sendAll);})();
</script>
```
