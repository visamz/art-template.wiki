##	模板语法

有两个版本的模板语法可以选择。

###	简洁语法

推荐使用，语法简单实用，利于读写。

```
{{if admin}}
    {{include 'admin_content'}}
    
    {{each list}}
        <div>{{$index}}. {{$value.user}}</div>
    {{/each}}
{{/if}}
```

[查看语法与演示](https://github.com/visamz/art-template/wiki/%E7%AE%80%E6%B4%81%E8%AF%AD%E6%B3%95%E7%89%88)

###	原生语法

```
<% if (admin){ %>
    <% include('admin_content') %>

    <% for (var i=0;i<list.length;i++) { %>
        <div><%=i%>. <%=list[i].user%></div>
    <% } %>
<% } %>
```

[查看语法与演示](https://github.com/visamz/art-template/wiki/%E5%8E%9F%E7%94%9F-js-%E6%A8%A1%E6%9D%BF%E8%AF%AD%E6%B3%95%E7%89%88)