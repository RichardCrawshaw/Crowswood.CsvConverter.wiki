This is a brain-dump of what is needed to implement configuration information in the CSV data.

# Scoping

Two scopes of values:
- Global Configuration

    Configuration values that apply to non-type data, or to all data types.

- Type configuration

    Configuration values that apply to just the specific data type.

This approach allows a cascade of configuration settings by having a global configuration item that is used if the data-type configuration item is not set.

# Existing default values

There are existing settings for *Property Prefix* and *Value Prefix*, that have values of 'Properties' and 'Values' respectively.
It makes sense for these to be migrated to being able to be defined in the configuration data, and to have both global and typed scopes.
If neither are specified then the current defaults, or the values defined by `Options`, should be used.

# Data Structure

Configuration data should follow the same format as other data.
```
GlobalConfig,<name>,<value>
TypeConfig,<data-type>,<name>,<value>
```
The only difference is that `GlobalConfig` does not have a *data-type* field.

I can see no mechanism of allowing user configuration of the prefix for `GlobalConfig`, and no benefit of allowing user configuration of the prefix for `TypeConfig`.
The only place that these could be configured is through `Options`, which isn't really user configuration.
