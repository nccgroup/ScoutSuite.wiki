> ⚠️ Warning: This is WIP - See [this PR](https://github.com/nccgroup/ScoutSuite/pull/1290) for details.

Here is the documentation of the most used components when creating a new partial. All components are defined in `ScoutSuite/frontend/src/components`. You can look at the "propTypes" of a component to understand when data it accepts. 

# Components

## `<InformationsWrapper />`

It's a simple wrapper for one or multiple `<PartialValue />` in the information section of a partial. If a partial doesn't have any tabs, you shouldn't wrap `<PartialValue />` in `<InformationsWrapper />`. 

**Example**
```js
<InformationsWrapper>
{/* One or more partial values */}
</InformationsWrapper>
```

**Props**
- `children` One or more `<PartialValue />` (required)



## `<TabsMenu />`

Creates a tab menu. The only valid childrens are one or more `<TabPane />`. 

**Example**
```js
<TabsMenu>
  {/* One or more tab pane */}
  <TabPane title="Tab 1"></TabPane>
  <TabPane title="Tab 2"></TabPane>
</TabsMenu>
```

**Props**
- `children` One or more `<TabPane />` (required)


## `<TabPane />`

Creates a tab menu. The only valid childrens are one or more `<TabPane />`. 

**Example**
```js
<TabPane
  title="Tab 1"
  disabled={someCondtion == isTrue}
>
  {/* Tab content */}
</TabPane>
```

**Props**
- `title: string` Name of the tab (required)
- `disabled: bool` Disables a tab (usually when their is no content. 
- `children` Tab content (required)
