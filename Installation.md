There are multiple ways to install the Versions plugin. You can choose whichever method you prefer:

### Download

[Download](https://github.com/lukasbestle/kirby-versions/archive/main.zip) and copy the plugin repository to `/site/plugins/versions`.

### Git submodule

```
git submodule add https://github.com/lukasbestle/kirby-versions.git site/plugins/versions
```

### Composer

```
composer require lukasbestle/kirby-versions
```

## Initial setup

The Versions plugin uses Git under the hood to store and archive versions.

To make the plugin work, you need to [set up a content Git repository](Initial-setup).
