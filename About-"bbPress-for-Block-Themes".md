## Description

WordPress plugin that enables bbPress for a full site editing WordPress block theme, fixing WSoD (White Screen of Death).

### What problem does it solve?

❓ _Do you want to use bbPress plugin, but it does not display on your website?_
❓ _Do you see <abbr title="White Screen of Death">WSoD</abbr> when visiting bbPress forum pages?_
❓ _Do you want to edit bbPress templates?_
❓ _Are you using a full site editing WordPress block theme?_

If you answered yes to these questions, you're in luck.

**bbPress for Block Themes** plugin fixes White Screen of Death for bbPress screens/views when you are using a WordPress block theme.

### What the plugin does NOT do?

- Plugin **does not provide CSS styles for bbPress** to look good with your theme.  
  Design is very specific thing to each theme. If you want to style your bbPress appearance, use [custom CSS code in Styles section of Site Editor](https://wordpress.org/documentation/article/styles-overview/#applying-custom-css), or use other means, such as 3rd party plugins.  
  You may especially need to style form fields, buttons and pagination.<br><br>
- Plugin **does not provide blocks** to tweak bbPress views to your liking.  
  bbPress plugin contains no blocks you can use to create custom forum layouts (as of February 2025). It only displays predefined forum layouts on your website using your theme's `page.html` template file.  
  However, in Site Editor you can edit "**bbPress content**" template. This template is used to display all bbPress content. (If you enable block editor for bbPress post types, you can further edit additional templates.)

### Have a question?

Please check out [frequently asked questions article](https://github.com/webmandesign/bbp-block-theme/wiki/Frequently-Asked-Questions).

<br><br>

## Installation

First you need to install and activate [**bbPress** plugin](https://wordpress.org/plugins/bbpress/), and use a block theme, such as [Twenty Twenty-Five](https://wordpress.org/themes/twentytwentyfive/).

1. [Download the plugin](https://github.com/webmandesign/bbp-block-theme/releases/download/1.0.0/bbp-block-theme.1.0.0.zip) to your computer.
2. Then unzip **bbPress for Block Themes** plugin download file and upload `bbp-block-theme` folder into the `…/wp-content/plugins/` directory on your website server.
3. Activate the plugin through the **Plugins** menu in WordPress admin area.

Plugin works immediately after activation.<br>
Additionally, you can enable block editor for bbPress post types in **Settings → Forums → "Block Theme Compatibility"** section.
