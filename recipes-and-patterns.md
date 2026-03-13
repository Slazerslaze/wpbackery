# WPBakery Recipes and Patterns

Ready-to-use layout patterns, programmatic operations, and common task solutions.

## Layout Recipes

### Two-Column Text

```
[vc_row][vc_column width="1/2"][vc_column_text]Left content[/vc_column_text][/vc_column][vc_column width="1/2"][vc_column_text]Right content[/vc_column_text][/vc_column][/vc_row]
```

### Hero Section with CTA

```
[vc_row full_width="stretch_row" css=".vc_custom_1{padding-top:80px !important;padding-bottom:80px !important;background-color:#1a1a2e !important;}"][vc_column][vc_custom_heading text="Welcome" font_container="tag:h1|font_size:48|text_align:center|color:%23ffffff"][vc_column_text css=".vc_custom_2{color:#cccccc !important;}"]<p style="text-align:center;">Subtitle text</p>[/vc_column_text][vc_btn title="Get Started" style="flat" shape="round" color="success" size="lg" align="center" link="url:%23"][/vc_column][/vc_row]
```

### Tabs with Content

```
[vc_row][vc_column][vc_tta_tabs style="modern" color="blue" active_section="1"][vc_tta_section title="Features" tab_id="features"][vc_column_text]Features content[/vc_column_text][/vc_tta_section][vc_tta_section title="Pricing" tab_id="pricing"][vc_column_text]Pricing content[/vc_column_text][/vc_tta_section][/vc_tta_tabs][/vc_column][/vc_row]
```

### Accordion FAQ

```
[vc_row][vc_column][vc_tta_accordion style="flat" shape="square" active_section="0" collapsible_all="true"][vc_tta_section title="How does it work?" tab_id="faq-1"][vc_column_text]Answer here.[/vc_column_text][/vc_tta_section][vc_tta_section title="What is the price?" tab_id="faq-2"][vc_column_text]Answer here.[/vc_column_text][/vc_tta_section][/vc_tta_accordion][/vc_column][/vc_row]
```

### Three-Column Image Row

```
[vc_row][vc_column width="1/3"][vc_single_image image="101" img_size="full" onclick="link_image"][/vc_column][vc_column width="1/3"][vc_single_image image="102" img_size="full" onclick="link_image"][/vc_column][vc_column width="1/3"][vc_single_image image="103" img_size="full" onclick="link_image"][/vc_column][/vc_row]
```

### Nested Rows for Complex Layouts

```
[vc_row][vc_column width="2/3"][vc_row_inner][vc_column_inner width="1/2"][vc_column_text]Nested left[/vc_column_text][/vc_column_inner][vc_column_inner width="1/2"][vc_column_text]Nested right[/vc_column_text][/vc_column_inner][/vc_row_inner][/vc_column][vc_column width="1/3"][vc_column_text]Sidebar[/vc_column_text][/vc_column][/vc_row]
```

### Full-Width Stretch Row with Parallax

```
[vc_row full_width="stretch_row" parallax="content-moving" parallax_image="456" css=".vc_custom_3{padding-top:100px !important;padding-bottom:100px !important;}"][vc_column][vc_custom_heading text="Parallax Section" font_container="tag:h2|font_size:42|text_align:center|color:%23ffffff"][/vc_column][/vc_row]
```

### Icon Boxes Row (Services)

```
[vc_row][vc_column width="1/3"][vc_icon type="fontawesome" icon_fontawesome="fas fa-cog" color="blue" size="xl" align="center"][vc_custom_heading text="Service 1" font_container="tag:h4|text_align:center"][vc_column_text]<p style="text-align:center;">Description text</p>[/vc_column_text][/vc_column][vc_column width="1/3"][vc_icon type="fontawesome" icon_fontawesome="fas fa-rocket" color="blue" size="xl" align="center"][vc_custom_heading text="Service 2" font_container="tag:h4|text_align:center"][vc_column_text]<p style="text-align:center;">Description text</p>[/vc_column_text][/vc_column][vc_column width="1/3"][vc_icon type="fontawesome" icon_fontawesome="fas fa-chart-line" color="blue" size="xl" align="center"][vc_custom_heading text="Service 3" font_container="tag:h4|text_align:center"][vc_column_text]<p style="text-align:center;">Description text</p>[/vc_column_text][/vc_column][/vc_row]
```

### CTA Banner with Button

```
[vc_row][vc_column][vc_cta h2="Ready to get started?" h4="Contact us today" txt_align="center" style="flat" color="blue" add_button="bottom" btn_title="Contact Us" btn_style="flat" btn_color="white" btn_size="lg" btn_link="url:%2Fcontact"][/vc_cta][/vc_column][/vc_row]
```

### Video with Text Overlay

```
[vc_row][vc_column width="1/2"][vc_video link="https://www.youtube.com/watch?v=dQw4w9WgXcQ" el_aspect="16-9"][/vc_column][vc_column width="1/2"][vc_custom_heading text="About Us" font_container="tag:h2|font_size:32"][vc_column_text]<p>Company description and narrative goes here.</p>[/vc_column_text][vc_btn title="Learn More" style="outline" color="blue" link="url:%2Fabout"][/vc_column][/vc_row]
```

## Programmatic Operations

### Create a Page with WPBakery Content

```php
$content = '[vc_row][vc_column][vc_column_text]Hello[/vc_column_text][/vc_column][/vc_row]';
$post_id = wp_insert_post([
    'post_title'   => 'My Page',
    'post_content' => $content,
    'post_status'  => 'publish',
    'post_type'    => 'page',
]);
update_post_meta($post_id, '_wpb_vc_js_status', 'true');
```

### Regenerate CSS Meta After Content Changes

```php
function regenerate_wpb_css($post_id) {
    $content = get_post_field('post_content', $post_id);
    preg_match_all('/css="([^"]*)"/', $content, $matches);
    $css = implode('', $matches[1] ?? []);
    update_post_meta($post_id, '_wpb_shortcodes_custom_css', $css);
}
```

### Bulk Update All Pages' CSS Meta

```php
$pages = get_posts(['post_type' => 'page', 'numberposts' => -1, 'fields' => 'ids']);
foreach ($pages as $pid) {
    regenerate_wpb_css($pid);
}
```

### Find Pages Using a Specific Element

```php
global $wpdb;
$rows = $wpdb->get_results(
    "SELECT ID, post_title FROM {$wpdb->posts}
     WHERE post_content LIKE '%[vc_video%' AND post_status = 'publish'"
);
```

### Replace Image IDs After Migration

```php
$id_map = [100 => 200, 101 => 201, 102 => 202]; // old => new
$post = get_post($post_id);
$content = $post->post_content;
foreach ($id_map as $old => $new) {
    $content = preg_replace('/image="' . $old . '"/', 'image="' . $new . '"', $content);
    $content = preg_replace('/(?<=,|images=")' . $old . '(?=,|")/', (string)$new, $content);
}
wp_update_post(['ID' => $post_id, 'post_content' => $content]);
```

## Regex Patterns

### Match Any vc_ Shortcode

```php
preg_match_all('/\[\\/?(vc_[a-z_]+)([^\]]*)\]/', $content, $matches);
```

### Extract All Image Attachment IDs

```php
preg_match_all('/image="(\d+)"/', $content, $matches);
$image_ids = array_unique($matches[1]);
```

### Extract All vc_link URLs

```php
preg_match_all('/link="([^"]*)"/', $content, $matches);
foreach ($matches[1] as $link_raw) {
    $parsed = vc_build_link($link_raw);
    echo $parsed['url'] . "\n";
}
```

### Use WordPress Built-In Shortcode Regex

```php
$pattern = get_shortcode_regex(['vc_row', 'vc_column', 'vc_column_text']);
preg_match_all('/' . $pattern . '/s', $content, $matches);
// $matches[2] = shortcode name
// $matches[3] = attributes string
// $matches[5] = content between tags
```

### Parse Shortcode Attributes

```php
$atts = shortcode_parse_atts($matches[3][$i]);
// Returns associative array of attr => value
```

## WP-CLI Operations

```bash
# Search and replace URLs (always --dry-run first)
wp search-replace 'old-url.com' 'new-url.com' wp_posts --include-columns=post_content --dry-run

# Strip ALL WPBakery shortcodes (dangerous — dry-run first!)
wp search-replace '\[\/?(vc_|wpb_)(.*?)\]' '' --regex wp_posts --include-columns=post_content --dry-run

# Export pages containing WPBakery content
wp post list --post_type=page --meta_key=_wpb_vc_js_status --meta_value=true --format=csv

# Check which pages use WPBakery
wp post meta list <post_id> --keys=_wpb_vc_js_status
```

## Important Gotchas

1. **Only ONE `textarea_html` per shortcode** — must have `param_name="content"` — stored between tags
2. **`vc_row_inner` cannot nest inside `vc_row_inner`** — only one nesting level
3. **Column widths must sum to 1** within a row
4. **Never switch to Classic Editor** after building with WPBakery — can break shortcode structure
5. **`save_always => false` (default)** means attributes matching defaults are omitted from the shortcode string
6. **Param dependencies** prevent saving: if parent param doesn't match, dependent param won't save
7. **Image attributes store attachment IDs** — after migration, IDs may not match; remap needed
8. **`vc_link` values are URL-encoded** — always use `vc_build_link()` to parse
9. **`textarea_raw_html` is base64-encoded** — `rawurldecode(base64_decode($content))`
10. **CSS classes use `vc_` prefix with Bootstrap 3** naming: `vc_col-sm-6`, etc.
11. **WooCommerce elements use different hooks** for removal: `vc_build_admin_page` / `vc_load_shortcode` at priority 11
12. **Module Manager disabling an element** calls `remove_shortcode()` — existing shortcodes render as raw text
13. **When editing `post_content` directly**, also update `_wpb_shortcodes_custom_css` meta if Design Options are involved
14. **Use `vc_map_get_attributes()` instead of `shortcode_atts()`** in WPBakery templates (since v4.6)
15. **CSS custom timestamps** should be unique per element — use `time()` or a counter when generating programmatically

## Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| Shortcodes show as raw text | Plugin disabled or post type not enabled | Activate WPBakery; enable post type in Role Manager |
| Design Options CSS not rendering | `_wpb_shortcodes_custom_css` meta missing/stale | Regenerate CSS meta; clear caches |
| Frontend editor won't load | Memory limit or JS conflict | Increase `WP_MEMORY_LIMIT` to 256M; disable conflicting plugins |
| "Missing WordPress default content area" | Theme template doesn't call `the_content()` | Fix theme template |
| WPBakery button spinning forever | PHP memory or plugin conflict | Increase memory; deactivate plugins one by one |
| Custom CSS not saving | `max_input_vars` too low | Increase to 5000+ in php.ini |
| Content broken after theme switch | Theme-specific shortcodes lost | Content with `vc_` shortcodes survives if WPBakery active |
| Module Manager disabled element raw | `remove_shortcode()` called | Re-enable element or strip shortcodes from affected posts |
| Caching shows stale content | Cache plugin serving old version | Clear WP + plugin + CDN + browser caches after changes |

## CSS Hierarchy

WPBakery CSS specificity, from lowest to highest priority:

1. WPBakery plugin default CSS
2. Theme CSS
3. WPBakery Global Custom CSS (Settings → Custom CSS)
4. Per-page Custom CSS (Page Settings → Custom CSS)
5. Design Options (inline `.vc_custom_*` rules with `!important`)
6. `el_class` with custom CSS rules
7. `vc_shortcodes_css_class` filter modifications
