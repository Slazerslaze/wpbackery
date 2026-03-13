# WPBakery Shortcode Reference

Complete attribute documentation for all built-in WPBakery Page Builder elements.

## Layout Shortcodes

### [vc_row] / [vc_row_inner]

```
[vc_row
  full_width=""                    <!-- "", "stretch_row", "stretch_row_content", "stretch_row_content_no_spaces" -->
  full_height=""                   <!-- "yes" or "" -->
  gap="0"                          <!-- 0,1,2,3,4,5,10,15,20,25,30,35 (px between columns) -->
  equal_height=""                  <!-- "yes" or "" -->
  columns_placement=""             <!-- "top", "middle", "bottom" (when equal_height) -->
  content_placement=""             <!-- "top", "middle", "bottom" -->
  video_bg=""                      <!-- "yes" or "" -->
  video_bg_url=""                  <!-- YouTube URL -->
  video_bg_parallax=""
  parallax=""                      <!-- "", "content-moving", "content-moving-fade" -->
  parallax_image=""                <!-- attachment ID -->
  parallax_speed_bg=""
  parallax_speed_video=""
  css_animation=""
  el_class=""
  el_id=""
  css=""
  disable_element=""               <!-- "yes" or "" -->
]...[/vc_row]
```

`vc_row_inner` has the same attributes but is used inside `vc_column` for nested layouts.

### [vc_column] / [vc_column_inner]

```
[vc_column
  width="1/1"                      <!-- fraction: "1/12" through "1/1" -->
  offset=""                        <!-- responsive: "vc_col-lg-6 vc_col-md-8 vc_col-xs-12 vc_hidden-sm" -->
  css_animation=""
  el_class=""
  el_id=""
  css=""
]...[/vc_column]
```

Column width fraction maps to CSS: `1/2` → `vc_col-sm-6`, `1/3` → `vc_col-sm-4`, `1/4` → `vc_col-sm-3`.

### [vc_section]

```
[vc_section
  full_width=""
  el_class=""
  el_id=""
  css=""
  css_animation=""
  disable_element=""
]...[/vc_section]
```

## Content Elements

### [vc_column_text] — Text Block (WYSIWYG)

```
[vc_column_text css="" el_class="" el_id="" css_animation=""]
  <p>HTML content goes here between tags</p>
[/vc_column_text]
```

Content between tags is the `textarea_html` param (`param_name="content"`).

### [vc_single_image] — Single Image

```
[vc_single_image
  image="123"                      <!-- attachment ID (integer) -->
  img_size="full"                  <!-- "thumbnail","medium","large","full" or "WxH" e.g. "200x100" -->
  source="media_library"           <!-- "media_library","external_link","featured_image" -->
  custom_src=""                    <!-- external URL (when source="external_link") -->
  alignment="center"              <!-- "left","right","center" -->
  style=""                         <!-- "","vc_box_border","vc_box_border_circle","vc_box_outline",
                                        "vc_box_shadow","vc_box_shadow_border","vc_box_shadow_3d",
                                        "vc_box_rounded" -->
  border_color=""
  onclick=""                       <!-- "","link_image","custom_link","zoom" -->
  link=""                          <!-- vc_link format (when onclick="custom_link") -->
  img_link_target="_self"          <!-- "_self","_blank" -->
  title=""
  add_caption=""                   <!-- "yes" or "" -->
  lazy_loading=""
  css_animation="" el_class="" el_id="" css=""
]
```

### [vc_gallery] — Image Gallery

```
[vc_gallery
  images="177,178,179"             <!-- comma-separated attachment IDs -->
  img_size="thumbnail"
  type="flexslider_fade"           <!-- "flexslider_fade","flexslider_slide","nivo","image_grid" -->
  onclick="link_image"             <!-- "link_image","custom_link","link_no_link" -->
  custom_links=""                  <!-- comma-separated URLs -->
  custom_links_target="_self"
  interval="0"                     <!-- auto-rotate: 0,3,5,10,15 seconds -->
  css_animation="" el_class="" el_id="" css=""
]
```

### [vc_btn] — Button

```
[vc_btn
  title="Click Me"
  style="modern"                   <!-- "modern","classic","flat","outline","3d","custom",
                                        "gradient","gradient-custom" -->
  shape="rounded"                  <!-- "rounded","square","round" -->
  color="blue"                     <!-- "blue","turquoise","pink","violet","peacoc","chino",
                                        "mulled_wine","vista_blue","black","grey","orange","sky",
                                        "green","juicy_pink","sandy_brown","purple","white","default" -->
  size="md"                        <!-- "xs","sm","md","lg" -->
  align="center"                   <!-- "left","right","center","inline" -->
  link="url:https%3A%2F%2Fexample.com|title:Click|target:_blank|rel:nofollow"
  button_block=""                  <!-- "true" for full-width -->
  add_icon=""                      <!-- "true" or "" -->
  i_type="fontawesome"             <!-- "fontawesome","openiconic","typicons","entypo",
                                        "linecons","monosocial","material" -->
  i_icon_fontawesome="fas fa-arrow-right"
  i_align="left"                   <!-- "left","right" -->
  custom_background=""             <!-- hex color (style="custom") -->
  custom_text=""                   <!-- hex color (style="custom") -->
  gradient_color_1="" gradient_color_2=""
  css_animation="" el_class="" el_id="" css=""
]
```

### [vc_custom_heading] — Custom Heading

```
[vc_custom_heading
  text="My Heading"
  font_container="tag:h2|font_size:36|text_align:center|color:%23000000|line_height:1.5"
  google_fonts="font_family:Open%20Sans%3A300%2C400|font_style:400%20regular%3A400%3Anormal"
  use_theme_fonts=""               <!-- "yes" to skip Google Fonts -->
  link=""                          <!-- vc_link format -->
  css_animation="" el_class="" el_id="" css=""
]
```

### [vc_icon] — Icon

```
[vc_icon
  type="fontawesome"
  icon_fontawesome="fas fa-adjust"
  color="blue"                     <!-- WPBakery color name or "custom" -->
  custom_color="#ff0000"
  background_style=""              <!-- "","rounded","rounded-outline","rounded-less",
                                        "boxed","boxed-outline" -->
  background_color="" custom_background_color=""
  size="md"                        <!-- "xs","sm","md","lg","xl" -->
  align="center"                   <!-- "left","right","center" -->
  link=""
  css_animation="" el_class="" el_id="" css=""
]
```

### [vc_tta_tabs] / [vc_tta_accordion] / [vc_tta_tour] — Tabbed Content

```
[vc_tta_tabs
  style="classic"                  <!-- "classic","modern","flat","outline" -->
  shape="rounded"                  <!-- "rounded","square","round" -->
  color="grey"
  spacing=""
  gap=""
  alignment=""
  autoplay=""                      <!-- "none" or seconds -->
  active_section="1"               <!-- 1-based index -->
  tab_position="top"               <!-- "top","bottom" (tabs); "left","right" (tour) -->
  no_fill_content_area=""
  css_animation="" el_class="" el_id="" css=""
]
  [vc_tta_section title="Tab 1" tab_id="tab-1"]
    [vc_column_text]Content[/vc_column_text]
  [/vc_tta_section]
[/vc_tta_tabs]
```

**vc_tta_accordion additions:**
- `c_icon=""` — `""`, `"chevron"`, `"plus"`, `"triangle"`
- `c_position=""` — `"left"`, `"right"`
- `collapsible_all=""` — `"true"` to allow all sections closed
- `active_section="0"` — 0 = all closed (if collapsible)

### [vc_tta_section] — Tab/Accordion Section

```
[vc_tta_section
  title="Section Title"
  tab_id="unique-id"               <!-- must be unique per page -->
  add_icon=""                      <!-- "true" or "" -->
  i_type="fontawesome"
  i_icon_fontawesome="fas fa-star"
  i_position=""
  el_class="" el_id="" css=""
]...[/vc_tta_section]
```

### [vc_toggle] — FAQ Toggle

```
[vc_toggle
  title="Question text"
  style="default"                  <!-- "default","simple","round","rounded","square","arrow","text_only" -->
  color="" custom_color=""
  size="md"                        <!-- "sm","md","lg" -->
  open="false"                     <!-- "true" or "false" -->
  css_animation="" el_class="" el_id="" css=""
]Answer content here[/vc_toggle]
```

### [vc_message] — Message Box

```
[vc_message
  message_box_style="classic"      <!-- "classic","standard","solid","solid-icon","outline","3d" -->
  message_box_color="info"         <!-- "info","success","warning","danger" -->
  icon_type="fontawesome"
  icon_fontawesome="fas fa-info-circle"
  css_animation="" el_class="" el_id="" css=""
]Message content here[/vc_message]
```

### [vc_separator] / [vc_text_separator]

```
[vc_separator
  color=""                         <!-- color name or "custom" -->
  custom_color="#cccccc"
  align="align_center"             <!-- "align_center","align_left","align_right" -->
  style=""                         <!-- "","dashed","dotted","double","shadow" -->
  border_width=""                  <!-- pixels -->
  el_width=""                      <!-- percentage -->
  css_animation="" el_class="" el_id="" css=""
]
```

`vc_text_separator` adds: `title=""`, `title_align="separator_align_center"`.

### [vc_progress_bar] — Progress Bar

```
[vc_progress_bar
  values="%5B%7B%22label%22%3A%22Development%22%2C%22value%22%3A%2290%22%7D%5D"
  units="%"
  bgcolor="bar_blue"               <!-- "bar_blue","bar_turquoise","bar_pink", etc. or "custom" -->
  custombgcolor="" customtxtcolor=""
  options=""                       <!-- "striped","animated" (comma-separated) -->
  css_animation="" el_class="" el_id="" css=""
]
```

Values is URL-encoded JSON: `[{"label":"Development","value":"90","color":"bar_blue"}]`

### [vc_pie] — Pie Chart

```
[vc_pie value="75" label_value="75" title="Skills" units="%" color="#f7f7f7"
  css_animation="" el_class="" el_id="" css=""]
```

### [vc_cta] — Call to Action

```
[vc_cta
  h2="Heading"
  h4="Subheading"
  txt_align="center"
  style="classic"                  <!-- "classic","flat","outline","3d","custom","gradient" -->
  shape="" color=""
  add_button="right"               <!-- "left","right","bottom","" -->
  btn_title="Click" btn_style="modern" btn_shape="rounded" btn_color="blue" btn_size="md"
  btn_link="url:%23|title:Click"
  add_icon=""                      <!-- "left","right","" -->
  i_type="fontawesome" i_icon_fontawesome=""
  css_animation="" el_class="" el_id="" css=""
]Optional content[/vc_cta]
```

### [vc_empty_space] — Spacer

```
[vc_empty_space height="32px" el_class="" el_id="" css=""]
```

### [vc_video] — Video Player

```
[vc_video title="" link="https://youtube.com/watch?v=..." el_width="" el_aspect="16-9"
  align="" css_animation="" el_class="" el_id="" css=""]
```

### [vc_gmaps] — Google Maps

```
[vc_gmaps link="" size="300" type="m" zoom="" css_animation="" el_class="" el_id="" css=""]
```

### [vc_raw_html] / [vc_raw_js] — Raw Code

```
[vc_raw_html el_class="" el_id="" css=""]BASE64_ENCODED_HTML[/vc_raw_html]
[vc_raw_js el_class="" el_id="" css=""]BASE64_ENCODED_JS[/vc_raw_js]
```

Content is **base64-encoded** for safe storage.

### [vc_hoverbox] — Hover Box

```
[vc_hoverbox
  primary_title="Front" primary_content="" primary_img=""
  hover_title="Back" hover_content="" hover_img=""
  shape="" hover_btn_title="" hover_btn_link=""
  hover_btn_color="" hover_btn_style="" hover_btn_shape="" hover_btn_size=""
  css_animation="" el_class="" el_id="" css=""
]
```

### [vc_widget_sidebar] — Widget Area

```
[vc_widget_sidebar sidebar_id="sidebar-1" el_class="" el_id="" css=""]
```

### [vc_flickr]

```
[vc_flickr flickr_id="" count="6" type="user" display="latest"
  css_animation="" el_class="" el_id="" css=""]
```

## Grid Shortcodes

### [vc_basic_grid] / [vc_masonry_grid]

```
[vc_basic_grid
  post_type="post"                 <!-- post type slug(s) -->
  max_items="10"
  items_per_page="10"
  style="" item=""                 <!-- grid element template ID -->
  grid_id="vc_gid:..."            <!-- unique grid identifier -->
  gap=""
  orderby="date" order="DESC"
  include="" exclude=""            <!-- post IDs -->
  taxonomies=""
  show_filter=""                   <!-- "yes" or "" -->
  filter_source="" filter_style="" filter_align="" filter_color="" filter_size=""
  filter_default_title="All"
  paging_design="" paging_color=""
  arrows_design="" arrows_color="" arrows_position=""
  css_animation="" el_class="" el_id="" css=""
]
```

### [vc_media_grid] / [vc_masonry_media_grid]

```
[vc_media_grid
  include="177,178,179"            <!-- attachment IDs -->
  grid_id="" gap="" item=""
  css_animation="" el_class="" el_id="" css=""
]
```

## WordPress Widget Shortcodes

All support `title=""`, `el_class=""`, `el_id=""`, `css=""`:

- `[vc_wp_search]`
- `[vc_wp_meta]`
- `[vc_wp_recentcomments number="5"]`
- `[vc_wp_calendar]`
- `[vc_wp_pages sortby="" exclude=""]`
- `[vc_wp_tagcloud taxonomy=""]`
- `[vc_wp_custommenu nav_menu=""]`
- `[vc_wp_text]content[/vc_wp_text]`
- `[vc_wp_posts number="5" show_date=""]`
- `[vc_wp_categories count="" hierarchical="" dropdown=""]`
- `[vc_wp_archives count="" dropdown=""]`
- `[vc_wp_rss url="" items="" show_summary="" show_author="" show_date=""]`
