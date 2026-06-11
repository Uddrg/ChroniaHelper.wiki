### chronia_fullcheat

Enable Variant Mode and Cheat Mode for a save

```
chronia_fullcheat
```

### chronia_get_keyboard_password_hash

Try getting the encrypted password for PasswordKeyboard

```
chronia_get_keyboard_password_hash [string: keyboard tag] [string: password] (bool: caseSensitive)
```

### chronia_get_password_hash

Try getting the encrypted keyboard-tag-combined password for PasswordKeyboard

```
chronia_get_password_hash [string: keyboard-tag-combined password] (bool: caseSensitive)
```

### chronia_flag

Set up a ChroniaHelper flag

```
chronia_flag [string: flag] (bool: state) (bool: global) (bool: temporary)
```

### chronia_flag_per_room

Set up a flag that only works in one room

```
chronia_flag_per_room [string: flag] (bool: state)
```