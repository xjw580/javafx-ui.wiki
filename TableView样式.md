### 演示
![demo](https://raw.githubusercontent.com/xjw580/images/main/javafx-ui-wiki/img/tableView.png)

### 样式类

1. 基类：table-view-ui

2. 大小类：table-view-ui-small、table-view-ui-big

3. 样式类：table-view-ui-upright

### 过滤器使用

```java
<TableView fx:id="tableViewSmallDemo" styleClass="table-view-ui, table-view-ui-small" prefHeight="200" >
    <columns>
        <!--userData="disable"表示禁用自动启用过滤-->
        <TableColumn text="学号" userData="disable">
            <cellValueFactory>
                <PropertyValueFactory property="id"/>
            </cellValueFactory>
        </TableColumn>
        <TableColumn text="姓名" fx:id="nameTableColumn">
            <cellValueFactory>
                <PropertyValueFactory property="name"/>
            </cellValueFactory>
        </TableColumn>
        <TableColumn text="性别" fx:id="sexTableColumn">
            <cellValueFactory>
                <PropertyValueFactory property="sex"/>
            </cellValueFactory>
        </TableColumn>
        <TableColumn text="年龄" fx:id="ageTableColumn">
            <cellValueFactory>
                <PropertyValueFactory property="age"/>
            </cellValueFactory>
        </TableColumn>
        <!--userData="date"表示使用日期过滤器，如要设置格式，在date后添加等号，等号后跟格式，userData="date=yyyy-MM-dd"，这是默认格式-->
        <TableColumn text="日期" fx:id="dateTableColumn" userData="date">
            <cellValueFactory>
                <PropertyValueFactory property="date"/>
            </cellValueFactory>
        </TableColumn>
    </columns>
    <fx:define>
        <TableFilterManagerGroup fx:id="filterGroup" tableView="$tableViewSmallDemo" autoRegisterColFilter="true"/>
    </fx:define>
</TableView>
```