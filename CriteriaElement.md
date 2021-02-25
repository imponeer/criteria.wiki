##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
# Imponeer\Database\Criteria\CriteriaElement

Defines base criteria element





## Methods

| Name | Description |
|------|-------------|
|[__construct](#criteriaelement__construct)|OrderByTrait constructor.|
|[__get](#criteriaelement__get)|For compatibility. Probably will be removed in feature
Gets variable value|
|[__isset](#criteriaelement__isset)|For compatibility. Probably will be removed in feature
Checks if variable value is set|
|[__set](#criteriaelement__set)|For compatibility. Probably will be removed in feature
Sets variable|
|[getBindData](#criteriaelementgetbinddata)|Gets data for rendered query for binding|
|[getGroupBy](#criteriaelementgetgroupby)|Gets group by value|
|[getLimit](#criteriaelementgetlimit)|Gets how many results to return|
|[getOrder](#criteriaelementgetorder)|Gets order|
|[getSort](#criteriaelementgetsort)|Gets sort field|
|[getStart](#criteriaelementgetstart)|Gets from what record number to return results (counting starts from 0)|
|[render](#criteriaelementrender)|Render the criteria string|
|[renderWhere](#criteriaelementrenderwhere)|Renders as 'where' SQL string|
|[setGroupBy](#criteriaelementsetgroupby)|Sets group by|
|[setLimit](#criteriaelementsetlimit)|Sets how many results to return|
|[setOrder](#criteriaelementsetorder)|Sets Order|
|[setSort](#criteriaelementsetsort)|Sets sort field|
|[setStart](#criteriaelementsetstart)|Sets from what record number to return results (counting starts from 0)|




### CriteriaElement::__construct

**Description**

```php
public __construct (void)
```

OrderByTrait constructor.



**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### CriteriaElement::__get

**Description**

```php
public __get (string $name)
```

For compatibility. Probably will be removed in feature
Gets variable value



**Parameters**

* `(string) $name`
: Variable name

**Return Values**

`mixed`




<hr />


### CriteriaElement::__isset

**Description**

```php
public __isset (string $name)
```

For compatibility. Probably will be removed in feature
Checks if variable value is set



**Parameters**

* `(string) $name`
: Variable name

**Return Values**

`mixed`




<hr />


### CriteriaElement::__set

**Description**

```php
public __set (string $name, mixed $value)
```

For compatibility. Probably will be removed in feature
Sets variable



**Parameters**

* `(string) $name`
: Variable name
* `(mixed) $value`
: Variable value

**Return Values**

`mixed`




<hr />


### CriteriaElement::getBindData

**Description**

```php
public getBindData (void)
```

Gets data for rendered query for binding



**Parameters**

`This function has no parameters.`

**Return Values**

`array`




<hr />


### CriteriaElement::getGroupBy

**Description**

```php
public getGroupBy (void)
```

Gets group by value



**Parameters**

`This function has no parameters.`

**Return Values**

`string`




<hr />


### CriteriaElement::getLimit

**Description**

```php
public getLimit (void)
```

Gets how many results to return



**Parameters**

`This function has no parameters.`

**Return Values**

`int`




<hr />


### CriteriaElement::getOrder

**Description**

```php
public getOrder (void)
```

Gets order



**Parameters**

`This function has no parameters.`

**Return Values**

`\Order`




<hr />


### CriteriaElement::getSort

**Description**

```php
public getSort (void)
```

Gets sort field



**Parameters**

`This function has no parameters.`

**Return Values**

`string`




<hr />


### CriteriaElement::getStart

**Description**

```php
public getStart (void)
```

Gets from what record number to return results (counting starts from 0)



**Parameters**

`This function has no parameters.`

**Return Values**

`int`




<hr />


### CriteriaElement::render

**Description**

```php
public render (bool $withBindVariables)
```

Render the criteria string



**Parameters**

* `(bool) $withBindVariables`
: Render with bind variables

**Return Values**

`string|null`




<hr />


### CriteriaElement::renderWhere

**Description**

```php
public renderWhere (bool $withBinds)
```

Renders as 'where' SQL string



**Parameters**

* `(bool) $withBinds`
: Render with bind variables

**Return Values**

`string`




<hr />


### CriteriaElement::setGroupBy

**Description**

```php
public setGroupBy (string $group)
```

Sets group by



**Parameters**

* `(string) $group`

**Return Values**

`self`




<hr />


### CriteriaElement::setLimit

**Description**

```php
public setLimit (int $limit)
```

Sets how many results to return



**Parameters**

* `(int) $limit`
: Limit for results

**Return Values**

`self`




<hr />


### CriteriaElement::setOrder

**Description**

```php
public setOrder (string|\Order $order)
```

Sets Order



**Parameters**

* `(string|\Order) $order`
: Order to set for this criteria element

**Return Values**

`self`




<hr />


### CriteriaElement::setSort

**Description**

```php
public setSort (string $sort)
```

Sets sort field



**Parameters**

* `(string) $sort`
: Database field name for sorting

**Return Values**

`self`




<hr />


### CriteriaElement::setStart

**Description**

```php
public setStart (int $start)
```

Sets from what record number to return results (counting starts from 0)



**Parameters**

* `(int) $start`
: Sets start position

**Return Values**

`self`




<hr />

