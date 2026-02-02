##### Table of contents  
[2.0 M1 Migration](#2.0m1)  
[2.0 M2 Migration](#2.0m2)  

# Before you start

'Jollyday' needs ***Java 17 or later.***

<a name="2.0m1"/>

# 2.0 M1 Migration

## Breaking Changes


### Update the base JDK to 17

The baseline for Jollyday will be JDK 17 beginning with Jollyday 2.0.0

See [#712](https://github.com/focus-shift/jollyday/issues/712)


### Avoid Redundant Configuration for Religious Holidays in `descriptionPropertiesKey`

The Jollyday library provides holiday definitions via XML configuration files and a Java API. In previous versions, holiday XML entries often duplicated the holiday type in the `descriptionPropertiesKey` attribute. For example:

```xml
<ChristianHoliday type="EASTER_MONDAY" descriptionPropertiesKey="christian.EASTER_MONDAY"/>
````

This redundancy can lead to unnecessary complexity, maintenance overhead, and potential inconsistencies in internationalization.

Issue [#866](https://github.com/focus-shift/jollyday/issues/866) introduces an enhancement to **remove redundant `descriptionPropertiesKey` values**. The new approach recommends relying on the `type` attribute alone unless a custom description is explicitly needed:

```xml
<ChristianHoliday type="EASTER_MONDAY"/>
```

This change simplifies XML configurations, reduces duplication, and makes the holiday definitions easier to maintain. Only include `descriptionPropertiesKey` if you need a custom label that differs from the default type-based description.

See [#866](https://github.com/focus-shift/jollyday/issues/866)


## Enhancements

### Migrate from Jackson 2 to Jackson 3

The `jollyday-jackson` module now uses Jackson 3 to take advantage of:

- Improved performance and memory efficiency  
- Compatibility with modern Java features  
- Reduced technical debt and better future-proofing

See [#863](https://github.com/focus-shift/jollyday/issues/863)


<a name="2.0m2"/>

# 2.0 M2 Migration

## Breaking Changes

* tbd

## Enhancements

