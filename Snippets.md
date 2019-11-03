#### User
```
<#if user ? has_content>[[User:${user?trim}|]]</#if>
```

#### List of categories
``` 
<#if categories ? has_content>
<#list categories ? split(",") as category>
[[Category:${category?trim}]]
</#list>
<#else>{{subst:unc}}
</#if>
```

#### Join cells
`=A2&" - "&B2`