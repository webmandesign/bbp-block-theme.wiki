## How does the plugin work?

First, this plugin works only if:
- you are _using a block theme_,
- and _bbPress plugin is active_.

The plugin modifies template hierarchy for bbPress content, adding compatibility with block themes. It also fixes bbPress content display in Post Content block.

Plugin also provides "**bbPress content**" template you can edit in Site Editor. (Make sure to use [**Post Content** block](https://wordpress.org/documentation/article/post-content-block/) in the template as bbPress uses it for displaying its views. Even for bbPress archives!)<br>
By default bbPress uses your theme's Page template to display its content. However, providing this new "**bbPress content**" template is adding a new layer of flexibility.

It also allows enabling block editor for bbPress post types, for additional modifications to bbPress templates in Site Editor.

<br><br>

## bbPress looks ugly, help!

Design is very specific thing to each theme. Please understand this plugin does not provide any CSS styles for bbPress.

If you want to style your bbPress appearance, use [custom CSS code in Styles section of Site Editor](https://wordpress.org/documentation/article/styles-overview/#applying-custom-css), or use other means, such as 3rd party plugins.<br><br>

You may especially need to style form fields, buttons and pagination.

**Tip**: If you want to make bbPress content different width from the other content on your website, you can either edit "**bbPress content**" template in Site Editor, or apply this custom CSS: `.bbpress { --wp--style--global--content-size: 45rem; }`.

<br><br>

## Are there any blocks I can use?

No, this plugin does not provide any blocks.

As of February 2025, bbPress plugin does not provide any blocks either, but you can use [its shortcodes](https://codex.bbpress.org/features/shortcodes/) in [**Shortcode** block](https://wordpress.org/documentation/article/shortcode-block/).

<br><br>

## Can I edit bbPress template?

Yes. The plugin provides dedicated "**bbPress content**" template in Site Editor.

This template displays all bbPress content and is derived from your theme's Page template. You can modify it to provide dedicated bbPress views without affecting your pages.

(Make sure to use [**Post Content** block](https://wordpress.org/documentation/article/post-content-block/) in the template as bbPress uses it for displaying its views. Even for bbPress archives!)

Additionally, after enabling block editor for bbPress post types in **Settings → Forums → "Block Theme Compatibility"** section of your WordPress admin, you can modify other bbPress templates in Site Editor.

<br><br>

## Where can I find options?

**Settings → Forums → "Block Theme Compatibility"** section in your WordPress admin.

In plugin options you can enable block editor for bbPress post types, which allows tweaking bbPress content templates in Site Editor.