Code
```html
<input id="{comboboxId}" 
       type="text" 
       value="MenuItem" 
       x-dom-data-type="value" 
       x-dom-feature="combobox" 
       x-dom-combobox-selectedText="菜单项" 
       x-dom-topOffset="-1" 
       x-dom-xhr-url="/api/application.setting.getCombobox.aspx" 
       x-dom-xhr-params="{applicationSettingGroupName:'应用管理_应用菜单展现方式'}" 
       class="form-control" 
       style="width:200px;" 
/> 
```

Attributes  

| Name                           | Description           |
| :--                            | :--                   |  
| x-dom-combobox-empty-item-text | 空白内容显示的文本信息  |
| x-dom-combobox-icon-hidden     | 隐藏图标               |
| x-dom-callback                 | 调用函数               |