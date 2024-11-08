# RFC Platform

## Rename device to driver

Everything is a driver

## Rename interface to something else

Interface is a weird term for what interfaces are right now. It does not interface with anything, it's a collection of attributes and other "interfaces" to group them together in an entity that share fonctionnality.

Proposals: class (matches sysfs class system), container, struct, group, bloc, box

## Underscore driver

Underscore is the driver containing all relevant info from the platform.

**It's for internal purposes only**

Topic: "_"

## Structure attribute

**must be retain** in order to avoid needing a scan mechanism

JSON payload.

### Info

Each level contains an optional "info" field with a `any` value.
The purpose is to let the platform, and the developer of a driver to pass info to the clients.
The format is entirely free, can be a JSON, a string, anything

### Model and manufacturer are attributes

`model` and `manufacturer` become attributes of a driver. They are optional.

Example: If you have a driver for a SSH connection, they don't make sense anymore.

### Tags

List of strings. Each tag represents an incentive for the app to understand better how to show/treat data.

We will have a fixed list of supported tags.

### Introduction of tags for drivers

To help the app understand if the driver is an instrument, a service, or anything else, we can tag a driver.

This way, you could have a tag `instrument`, that would tell the app to expect these `model` and `manufacturer` attributes.

Could then help to show clear info for the user that this is an instrument etc.

### Clear separation of tags and info

With this reflexion we could imagine that `info` could serve this purpose and be used to provide info like `model` and `manufacturer`.

But this is going to be very error prone if the format is not exactly correct. Tags are well-known, defined, and not flexible. Which is nice for apps, less implicit == less bugs.

### Format

#### Top

```json
{
    "drivers": [
        <DRIVER OBJECT>
    ],
    "info" = <any>
}
```

#### Driver object

```json
<driver_name>: {
    "interfaces": [
        <INTERFACE_OBJECT>
    ],
    "attributes": [
        <ATTRIBUTE_OBJECT>
    ],
    tags: [list_of_strings],
    "info": <any>
}
```

#### Interface object

Interfaces can be nested

```json
<interface_name>: {
    "interfaces": [
        <INTERFACE_OBJECT>
    ],
    "attributes": [
        <ATTRIBUTE_OBJECT>
    ],
    "tags": [list_of_strings],
    "info": <any>
}
```

Note that the JSON object for interfaces is exactly the same than driver.

Makes sense, interfaces are optional "virtual" representation of data, but a driver is a none optional representation of data too.

The key difference is that a driver is a top-level topic, it's mandatory, and interfaces cannot live on their own without a driver.

#### Attribute object

```json
<attribute_name>: {
    "type": <type>,
    "mode": <mode>,
    "info": <any>
}

```

##### Type

String

List of known types (number, string, bool, JSON object), with array variants.

##### Mode

Either RW, RO, WO **from the client perspective**.
