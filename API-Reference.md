# NotyfService

## Methods

All the examples shown below assume the service has been injected as:

```javascript
constructor(private notyf: NotyfService) {}
```

### `alert`

Opens an error toast

Param | Type | Default | Details
------------ | ------------- | ------------- | -------------
message | `string` | N/A | Message displayed in the toast

##### Example

```javascript
this.notyf.alert('Cannot process the request at this moment')
```

### `success`

Opens an success toast

Param | Type | Default | Details
------------ | ------------- | ------------- | -------------
message | `string` | N/A | Message displayed in the toast

##### Example

```javascript
this.notyf.success('Package succesfully registered')
```

### `info`
Opens an info toast

Param | Type | Default | Details
------------ | ------------- | ------------- | -------------
message | `string` | N/A | Message displayed in the toast

##### Example

```javascript
this.notyf.info('Remember to save changes before leaving')
```