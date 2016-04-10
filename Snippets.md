#### List of categories
``` 
<#if categories ? has_content>
<#list categories ? split(",") as category>
[[Category:${category?trim}]]
</#list>
<#else>{{subst:unc}}
</#if>
```