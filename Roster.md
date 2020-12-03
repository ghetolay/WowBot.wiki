# Roster documentation

## Users

To set your main spec you just need to react to the according emoji.
You can then set as many off spec as you want by reacting to other emojis.
To remove a spec you react again(remove reaction) on the emoji. If you remove your main spec the first off spec set will be turned to main.

### Changing main spec
To change your main spec you have to first react to 🥇 and then react to your main spec. It can be a new or an already selected spec.

__Being part of roster is mandatory for other features like calendar.__

## Admin

### create
```
!roster _title_ default?
```
| Param | required | description |
|-------|----------|-------------|
|`_title_`|**required**|Name of the roster. You can set a title with spaces by surrounding it with `""`. ex: `"My fancy name"`|
|`_default_`|*optional*|The literal string `default` to set this roster as default. Setting a roster as default will silently discard any roster already set by default without any warning nor error.|

### management
TODO commands:
  - add, remove, change player's spec.
  - list all rosters and show which is default
  - set a roster as default after creation