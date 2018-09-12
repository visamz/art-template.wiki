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

[查看语法与演示](https://visamz.github.io/art-template/doc/syntax-simple.html)

###	原生语法

```
<% if (admin){ %>
    <% include('admin_content') %>

    <% for (var i=0;i<list.length;i++) { %>
        <div><%=i%>. <%=list[i].user%></div>
    <% } %>
<% } %>
```

[查看语法与演示](https://visamz.github.io/art-template/doc/syntax-native.html)