# Landing Page Dynamic with ACF

> Complete guide for converting static HTML landing pages into dynamic WordPress templates using Advanced Custom Fields (ACF).

## Tested on
1. Qween CLI

---

## 📋 Table of Contents

1. [Project Structure](#project-structure)
2. [ACF Field Configuration](#acf-field-configuration)
3. [Template Development](#template-development)
4. [Image Handling](#image-handling)
5. [Link Field Pattern](#link-field-pattern)
6. [Icon Selection](#icon-selection)
7. [Common Issues & Solutions](#common-issues--solutions)
8. [QA Checklist](#qa-checklist)
9. [Code Examples](#code-examples)
10. [Quick Reference](#quick-reference)

---

## Project Structure

```
landing-page/
├── acf-export.json                # ACF field configuration (import to WP)
├── template.php                   # Main template file
├── functions.php                  # Helper functions
├── parts/                         # Section template parts
│   ├── header_section.php
│   ├── about_us_section.php
│   ├── services_section.php
│   ├── testimonial_section.php
│   ├── faq_section.php
│   ├── cta_section.php
│   └── footer_section.php
├── static/                        # Original static HTML (reference)
│   ├── version-a/
│   └── version-b/
├── css/                           # Compiled styles
├── js/                            # Scripts
└── assets/                        # Images, fonts, etc.
```

---

## ACF Field Configuration

### Field Type Selection

| Content Type | ACF Field Type | Return Format | Notes |
|-------------|----------------|---------------|-------|
| **Single Image** | `image` | `id` | Use `wp_get_attachment_image()` |
| **Multiple Images** | `gallery` | `id` | For fixed count (e.g., 3 images) |
| **Repeater Images** | `repeater` + `image` | `id` | For dynamic count |
| **Text Content** | `text` | - | Short text (titles, labels) |
| **Rich Content** | `wysiwyg` | - | Paragraphs with formatting |
| **Buttons/Links** | `link` | `array` | Stores url, title, target |
| **Icon Selection** | `select` | `value` | Predefined icon classes |
| **Numbers** | `number` | - | For counters, percentages |
| **Groups** | `group` | - | Only if multiple related fields |

### ACF Field Naming Conventions

```php
// Prefix fields by section
field_{section}_{element}

// Examples:
field_header_logo
field_header_email_link
field_about_us_image
field_about_us_badge_text
field_footer_badge_1
field_footer_contact_info
```

### Avoid Unnecessary Group Wrappers

❌ **Bad** (Creates nested arrays):
```php
header_email_cta (group)
  └── link (link field)
      ├── url
      ├── title
      └── target

// Access: $header_email_cta['link']['url'] ❌
```

✅ **Good** (Direct access):
```php
header_email_link (link field)
  ├── url
  ├── title
  └── target

// Access: $header_email_link['url'] ✅
```

---

## Template Development

### Basic Template Structure

**template.php** (Main template file):
```php
<?php
/**
 * Template Name: Landing Page
 */

get_header();

if (have_rows('page_content_flexible')):
    while (have_rows('page_content_flexible')): the_row();
        get_template_part('parts/' . get_row_layout());
    endwhile;
endif;

get_footer();
?>
```

### Section Template Pattern

**parts/example_section.php**:
```php
<?php
/**
 * Example Section Part
 */

// 1. Get all fields at top
$title = get_sub_field('title');
$description = get_sub_field('description');
$image = get_sub_field('image');
$link = get_sub_field('link');
?>

<!-- 2. Match static HTML structure exactly -->
<section class="py-12 lg:py-24">
    <div class="container">
        <!-- 3. Always output wrapper elements (match static) -->
        <div class="wrapper-class">
            <!-- 4. Conditionals only for content inside -->
            <?php if ($title): ?>
                <h2><?php echo esc_html($title); ?></h2>
            <?php endif; ?>
            
            <?php if ($description): ?>
                <?php echo $description; ?>
            <?php endif; ?>
        </div>
    </div>
</section>
```

### Key Principles

1. **Match Static Structure Exactly**
   - All wrapper `<div>` tags should always be present
   - Only content inside should be conditional
   - All CSS classes must match exactly

2. **Proper Escaping**
   ```php
   esc_html($text)      // For text content
   esc_url($url)        // For URLs
   esc_attr($class)     // For attributes
   esc_js($js)          // For JavaScript
   ```

3. **Empty Checks**
   ```php
   // Simple field
   if ($field): ... endif;
   
   // Link field (array)
   if ($link && !empty($link['url'])): ... endif;
   
   // Repeater
   if (have_rows('repeater_name')): ... endif;
   ```

---

## Image Handling

### Use `wp_get_attachment_image()`

❌ **Don't do this**:
```php
$image = get_sub_field('image'); // Returns array
?>
<img src="<?php echo $image['url']; ?>" 
     alt="<?php echo $image['alt']; ?>"
     width="<?php echo $image['width']; ?>"
     height="<?php echo $image['height']; ?>">
```

✅ **Do this**:
```php
$image_id = get_sub_field('image'); // Returns ID
?>
<?php if ($image_id): ?>
    <?php echo wp_get_attachment_image($image_id, 'large', false, [
        'class' => 'w-full h-auto',
        'loading' => 'lazy',
        'width' => '155',
        'height' => '84'
    ]); ?>
<?php endif; ?>
```

### Benefits of `wp_get_attachment_image()`:
- ✅ Automatic srcset generation
- ✅ Proper alt text from media library
- ✅ Responsive image support
- ✅ Better performance
- ✅ WordPress standard function

### Image Size Selection

| Usage | Size | Notes |
|-------|------|-------|
| Hero/Banner | `full` | Full resolution |
| Content images | `large` | Good balance |
| Thumbnails/Icons | `thumbnail` | Small, fast |
| Logos | `medium` | Medium size |

---

## Link Field Pattern

### ACF Configuration
- **Field Type**: `link`
- **Return Format**: `array`

### Usage Pattern

```php
$link = get_sub_field('link');

if ($link && !empty($link['url'])):
    ?>
    <a href="<?php echo esc_url($link['url']); ?>"
       target="<?php echo !empty($link['target']) ? esc_attr($link['target']) : '_self'; ?>"
       class="btn">
        <?php echo esc_html($link['title']); ?>
    </a>
<?php endif; ?>
```

### Link Field Properties

| Property | Type | Description |
|----------|------|-------------|
| `url` | string | The link URL |
| `title` | string | Link text (use for button text) |
| `target` | string | `_blank`, `_self`, or empty |

### Common Patterns

**Email Link**:
```
URL: mailto:info@example.com
Title: info@example.com
Target: _self
```

**Phone Link**:
```
URL: tel:+1234567890
Title: +1 (234) 567-890
Target: _self
```

**External Link**:
```
URL: https://example.com
Title: Visit Website
Target: _blank
```

**Internal Anchor**:
```
URL: #contact-form
Title: Book Your Consultation
Target: _self
```

---

## Icon Selection

### ACF Configuration

```json
{
    "type": "select",
    "name": "icon_class",
    "choices": {
        "": "Select Icon",
        "icon-instagram": "Instagram",
        "icon-facebook": "Facebook",
        "icon-twitter": "Twitter",
        "icon-youtube": "YouTube",
        "icon-mail": "Mail",
        "icon-phone": "Phone",
        "icon-location": "Location"
    },
    "return_format": "value",
    "allow_null": 1
}
```

### Usage Pattern

```php
$icon_class = get_sub_field('icon_class');
$link = get_sub_field('link');

if ($icon_class && $link && !empty($link['url'])):
    ?>
    <a href="<?php echo esc_url($link['url']); ?>">
        <span class="<?php echo esc_attr($icon_class); ?>"></span>
    </a>
<?php endif; ?>
```

---

## Common Issues & Solutions

### 1. Logo Size Mismatch

**Problem**: Logo appears larger in dynamic version.

**Solution**: Add explicit width/height attributes.
```php
<?php echo wp_get_attachment_image($logo_id, 'medium', false, [
    'class' => 'h-auto',
    'width' => '155',
    'height' => '84'
]); ?>
```

### 2. Gap/Spacing Issues

**Problem**: Extra gaps between elements.

**Cause**: WYSIWYG content has its own `<p>` tags conflicting with CSS selectors.

**Solution**: Wrap WYSIWYG output properly.
```php
<div class="[&_p]:mt-6">
    <?php echo $description; ?>  <!-- WYSIWYG with <p> tags -->
</div>
```

### 3. count() TypeError

**Problem**: `count(): Argument #1 must be of type Countable|array, false given`

**Cause**: Calling `get_sub_field()` outside the loop returns `false`.

**Solution**:
```php
// ❌ Wrong
$total = count(get_sub_field('images'));

// ✅ Right
$images = get_sub_field('images');
$total = is_array($images) ? count($images) : 0;
```

### 4. Missing ACF Fields

**Problem**: PHP uses field but ACF doesn't have it.

**Solution**: Always verify ACF JSON has all fields:
```bash
# Search for field in ACF JSON
grep '"field_name"' acf-export.json
```

### 5. JavaScript Variable Undefined

**Problem**: `locations is not defined`

**Cause**: Variable name mismatch (snake_case vs camelCase).

**Solution**: Match the expected variable name exactly.
```php
<script>
    const locations = <?php echo json_encode($locations); ?>;
</script>
```

### 6. Layout Collapse

**Problem**: Section layout breaks when fields are empty.

**Solution**: Always output wrapper elements.
```php
<!-- ✅ Always present -->
<div class="wrapper">
    <?php if ($content): ?>
        <p><?php echo $content; ?></p>
    <?php else: ?>
        <p>Default content</p>
    <?php endif; ?>
</div>
```

### 7. Repeater Image Count Logic

**Problem**: Need different classes for first/last/middle items.

**Solution**:
```php
<?php
$total = count(get_sub_field('images'));
$index = 0;

while (have_rows('images')): the_row();
    $image = get_sub_field('image');
    
    // First and last get pt-5, middle doesn't
    $pt_class = '';
    if ($total > 1) {
        $pt_class = ($index === 0 || $index === $total - 1) ? 'pt-5' : '';
    }
    ?>
    <figure class="h-full <?php echo esc_attr($pt_class); ?>">
        <?php echo wp_get_attachment_image($image, 'large'); ?>
    </figure>
    <?php
    $index++;
endwhile;
?>
```

---

## QA Checklist

### Before Importing ACF

- [ ] All image fields set to return `id`
- [ ] All link fields set to return `array`
- [ ] All icon fields changed to `select` type
- [ ] No unnecessary group wrappers
- [ ] Field names match PHP variables
- [ ] Required fields marked appropriately
- [ ] JSON file is valid (run through validator)

### After Creating Template Parts

- [ ] Run PHP syntax check: `php -l parts/*.php`
- [ ] All HTML classes match static exactly
- [ ] All wrapper elements always present
- [ ] Proper escaping on all outputs
- [ ] Empty checks before accessing array keys
- [ ] Image sizes appropriate for usage
- [ ] Link fields check for `url` existence
- [ ] No unused variables

### Visual QA

- [ ] Logo sizes match static
- [ ] Spacing/gaps match static
- [ ] All sections have correct padding
- [ ] Images load with proper dimensions
- [ ] Buttons/links work correctly
- [ ] Mobile responsive layout works
- [ ] JavaScript functionality works (filters, sliders)
- [ ] No console errors in browser

### ACF Field Verification

```bash
# Check if field exists in ACF JSON
grep -c '"field_name"' acf-export.json

# List all section layouts
grep '"name": ".*_section"' acf-export.json

# Find all link fields
grep -B2 '"type": "link"' acf-export.json
```

---

## Code Examples

### Complete Section Template

```php
<?php
/**
 * Complete Section Example
 */

// Get fields
$title = get_sub_field('title');
$subtitle = get_sub_field('subtitle');
$description = get_sub_field('description');
$image = get_sub_field('image');
$link = get_sub_field('link');
?>

<section class="py-12 lg:py-24">
    <div class="container">
        <!-- Header -->
        <div class="max-w-xl mx-auto text-center mb-12">
            <?php if ($subtitle): ?>
                <span class="uppercase text-primary"><?php echo esc_html($subtitle); ?></span>
            <?php endif; ?>
            
            <?php if ($title): ?>
                <h2 class="font-bold mb-4"><?php echo esc_html($title); ?></h2>
            <?php endif; ?>
            
            <?php if ($description): ?>
                <div class="text-black/80">
                    <?php echo $description; ?>
                </div>
            <?php endif; ?>
        </div>

        <!-- Image -->
        <?php if ($image): ?>
            <figure class="mb-8">
                <?php echo wp_get_attachment_image($image, 'large', false, [
                    'class' => 'w-full h-auto',
                    'loading' => 'lazy'
                ]); ?>
            </figure>
        <?php endif; ?>

        <!-- CTA -->
        <?php if ($link && !empty($link['url'])): ?>
            <div class="text-center">
                <a href="<?php echo esc_url($link['url']); ?>"
                   target="<?php echo !empty($link['target']) ? esc_attr($link['target']) : '_self'; ?>"
                   class="btn btn-primary">
                    <?php echo esc_html($link['title']); ?>
                </a>
            </div>
        <?php endif; ?>
    </div>
</section>
```

### Repeater with Alternating Classes

```php
<?php if (have_rows('items')): ?>
    <div class="grid grid-cols-2 gap-4">
        <?php
        $index = 0;
        while (have_rows('items')): the_row();
            $image = get_sub_field('image');
            $title = get_sub_field('title');
            
            // Alternating animation
            $aos = ($index % 2 === 0) ? 'fade-right' : 'fade-left';
            ?>
            <div class="item" data-aos="<?php echo esc_attr($aos); ?>">
                <?php if ($image): ?>
                    <?php echo wp_get_attachment_image($image, 'thumbnail'); ?>
                <?php endif; ?>
                <?php if ($title): ?>
                    <h3><?php echo esc_html($title); ?></h3>
                <?php endif; ?>
            </div>
            <?php
            $index++;
        endwhile; ?>
    </div>
<?php endif; ?>
```

### Gallery with Specific Classes

```php
<?php
$gallery = get_sub_field('gallery');
?>

<?php if ($gallery && is_array($gallery) && count($gallery) === 3): ?>
    <div class="flex gap-3">
        <?php foreach ($gallery as $index => $image_id): ?>
            <?php
            // First and last get pt-5, middle doesn't
            $pt_class = ($index === 0 || $index === 2) ? 'pt-5' : '';
            ?>
            <figure class="h-full <?php echo esc_attr($pt_class); ?>">
                <?php echo wp_get_attachment_image($image_id, 'large', false, [
                    'class' => 'h-full w-full',
                    'loading' => 'lazy'
                ]); ?>
            </figure>
        <?php endforeach; ?>
    </div>
<?php else: ?>
    <!-- Fallback: 3 default images -->
    <div class="flex gap-3">
        <figure class="h-full pt-5">
            <img src="default-1.jpg" class="h-full w-full">
        </figure>
        <figure class="h-full">
            <img src="default-2.jpg" class="h-full w-full">
        </figure>
        <figure class="h-full pt-5">
            <img src="default-3.jpg" class="h-full w-full">
        </figure>
    </div>
<?php endif; ?>
```

### JavaScript Data Export

```php
<?php
// Build array for JavaScript
$locations_array = [];
if (have_rows('locations')):
    while (have_rows('locations')): the_row();
        $image_id = get_sub_field('image');
        $title = get_sub_field('title');
        $state = get_sub_field('state');
        
        $locations_array[] = [
            'name' => $title,
            'image' => $image_id ? wp_get_attachment_image_url($image_id, 'large') : '',
            'state' => $state
        ];
    endwhile;
endif;

$unique_states = array_unique(array_column($locations_array, 'state'));
?>

<!-- Output for JavaScript -->
<script>
    const locations = <?php echo json_encode($locations_array); ?>;
</script>

<!-- Use data attribute for filtering -->
<div class="location-item" data-state="<?php echo esc_attr($state); ?>">
    <!-- content -->
</div>
```

---

## Quick Reference

### ACF Field Types Quick Setup

```yaml
# Image field (return ID)
type: image
return_format: id

# Link field (return array)
type: link
return_format: array

# Icon select field
type: select
return_format: value
allow_null: 1
choices:
  "": "Select Icon"
  "icon-instagram": "Instagram"
  "icon-facebook": "Facebook"

# Gallery (fixed 3 images)
type: gallery
return_format: id
min: 3
max: 3

# Repeater with image
type: repeater
sub_fields:
  - name: image
    type: image
    return_format: id
```

### Common PHP Patterns

```php
// Simple text
if ($title): echo esc_html($title); endif;

// WYSIWYG (no escaping needed)
if ($description): echo $description; endif;

// Image with wp_get_attachment_image
if ($image_id): echo wp_get_attachment_image($image_id, 'size'); endif;

// Link field
if ($link && !empty($link['url'])):
    echo '<a href="' . esc_url($link['url']) . '">' . esc_html($link['title']) . '</a>';
endif;

// Repeater
if (have_rows('items')):
    while (have_rows('items')): the_row();
        // content
    endwhile;
endif;

// Gallery
if ($gallery && is_array($gallery)):
    foreach ($gallery as $image_id):
        // content
    endforeach;
endif;

// Safe count
$items = get_sub_field('items');
$total = is_array($items) ? count($items) : 0;
```

### Useful Commands

```bash
# Check PHP syntax
php -l parts/*.php

# Search for field in ACF
grep '"field_name"' acf-export.json

# List all layouts
grep '"name": ".*_section"' acf-export.json

# Validate JSON
python3 -c "import json; json.load(open('acf-export.json'))"

# Find all link field usage
grep -n "get_sub_field.*link" parts/*.php
```

---

## Summary

This guide covers the complete workflow for creating dynamic WordPress landing pages with ACF:

1. **Analyze static HTML** - Understand structure and classes
2. **Configure ACF fields** - Match content types appropriately
3. **Create template parts** - Match static structure exactly
4. **Use proper functions** - `wp_get_attachment_image()` for images
5. **Follow patterns** - Link fields, icon selects, repeaters
6. **QA thoroughly** - Check structure, classes, and functionality

### Key Takeaways

- ✅ **Always use `wp_get_attachment_image()`** for images (returns proper srcset, alt, etc.)
- ✅ **Link fields return arrays** - access `['url']`, `['title']`, `['target']`
- ✅ **Match static HTML exactly** - wrappers always present, conditionals only for content
- ✅ **Avoid group wrappers** - use direct fields when possible
- ✅ **Escape all output** - `esc_html()`, `esc_url()`, `esc_attr()`
- ✅ **Check for empty values** - especially for array keys
- ✅ **Test with empty fields** - ensure layout doesn't break

By following these patterns and best practices, you can efficiently convert any static HTML landing page into a flexible, dynamic WordPress template.

---

**Version**: 1.0  
**License**: MIT
