# Shopify Theme Bug Fixes

Common theme problems I find on Shopify stores, how to spot them, and how to fix them. Always work on a duplicate of your theme, and test before you publish.

## 1. Leftover code from an uninstalled app
**How to spot it:** the app is gone, but the store still loads its scripts or styles. Search the theme code for the app's name.

**Fix:** remove the line that calls the app's snippet, then delete the unused snippet and asset files.

```liquid
{% render 'old-app-snippet' %}
```

Before you delete anything, download a backup of the theme. Never remove `{{ content_for_header }}` or code you do not understand. If you are not sure, check the app's removal guide or ask the app's support.

## 2. Page jumps while loading (layout shift)
**How to spot it:** PageSpeed Insights reports a high CLS score, and images appear without reserved space.

**Fix:** use `image_tag`, which adds width and height for you.

```liquid
{{ image | image_url: width: 800 | image_tag }}
```

Banners, popups and app widgets that load late can also cause shifts. Give them a fixed space in the layout.

## 3. The same library loads more than once
**How to spot it:** open DevTools, go to the Network tab, and look for several jQuery files. You can also search the theme code for "jquery".

**Fix:** keep one copy and remove the extra script tags. Then test menus, sliders and apps, because some may depend on it.

## 4. A script blocks the page from showing
**How to spot it:** Lighthouse flags render-blocking resources.

**Fix:** add `defer` to scripts that do not need to run first.

```html
<script src="{{ 'theme.js' | asset_url }}" defer></script>
```

Test afterwards. Inline scripts that depend on that file can break.

## 5. A section does not show in the theme editor
**How to spot it:** the section file exists, but it is missing from the "Add section" list.

**Fix:** add a schema with a preset at the bottom of the section file.

```liquid
{% schema %}
{
  "name": "My section",
  "settings": [],
  "presets": [{ "name": "My section" }]
}
{% endschema %}
```

This applies to Online Store 2.0 themes that use JSON templates. A section file can have only one `{% schema %}` tag.

## 6. A feature stops working (menu, cart, slider)
**How to spot it:** open DevTools, go to the Console tab, and look for red errors.

**Fix:** the error names a file and line. Common causes are a script that loads before the code it needs, or a file that was removed but is still referenced.

## Safe workflow
1. Duplicate your live theme
2. Fix on the copy
3. Test, then publish only when you approve

Every theme is different. Shopify can change how themes work, so check the current Shopify developer docs before you apply a fix.

## Need help?
Have one of these problems? [Message me on Upwork](https://www.upwork.com/freelancers/~0146d6116bf5ce755f) and send your store link.
