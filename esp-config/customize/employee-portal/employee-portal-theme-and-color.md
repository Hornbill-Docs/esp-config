# Theme and Color Configuration

## Overview

The Employee Portal supports three themes:

- Light Mode
- Dark Mode
- High Contrast Mode

Users can select their preferred theme regardless of how the administrator configures the Employee Portal. When designing and configuring the Employee Portal, consider how it will appear in all three themes.

## How themes handle customizations

Light Mode uses the administrator's color and styling customizations.

When a user switches to Dark or High Contrast Mode, the Employee Portal uses the default styling and colors associated with the selected theme instead of the administrator's general color customizations. This behavior is intentional and helps maintain readability, accessibility, and visual consistency.

However, configured content, such as text, logos, graphics, and background images, is retained across all three themes.

| Configuration | Light Mode | Dark Mode | High Contrast Mode |
| --- | --- | --- | --- |
| General color customizations | Custom values | Theme defaults | Theme defaults |
| General widget styling | Custom values | Theme defaults | Theme defaults |
| Configured text content | Retained | Retained | Retained |
| Logos and images | Retained | Retained | Retained |
| Header background images | Retained | Retained | Retained |
| Explicitly configured Links widget colors | Custom values | Custom values | Custom values |

## Links widgets

Links widgets are an exception to these theme defaults.

When text and background colors are explicitly configured within a Links widget, these colors are retained regardless of the theme selected by the user.

When possible, leave these color settings unset. This allows the widget to inherit the appropriate colors from the active theme.

If custom colors are required, ensure that they provide sufficient contrast and remain visually consistent across all three themes.

## Images, logos, and graphics

Unlike general color customizations, images are not automatically adapted when a user switches themes.

The Employee Portal displays the same images, logos, graphics, and header background images in every theme.

An image that works well in Light Mode may be unsuitable for Dark Mode or High Contrast Mode.

When selecting or creating images for the Employee Portal:

- Consider how images will appear against both light and dark backgrounds.
- Ensure that logos with transparent backgrounds remain clearly visible in all themes.
- Avoid using images containing text that may become difficult to read against different backgrounds.
- Consider how large, bright background images may affect the overall appearance of the portal in Dark Mode.
- Ensure that important information within graphics remains readable in High Contrast Mode.
- Where appropriate, use neutral or self-contained image designs that do not depend on the surrounding theme.

The objective is to provide a consistent and visually accessible experience without compromising the user's theme preference.

## Accessibility and color contrast

When explicitly configuring colors or selecting images containing text, consider the Web Content Accessibility Guidelines (WCAG) recommendations for color contrast:

- Normal text should have a minimum contrast ratio of 4.5:1.
- Large text should have a minimum contrast ratio of 3:1.

Where possible, allow the Employee Portal to manage theme-specific colors automatically.

## Testing your configuration

Administrators should review their Employee Portal configuration in all three themes before making it available to users.

Pay particular attention to:

- Logos and header background images.
- Images and graphics containing text.
- Links widgets with explicitly configured colors.
- Text readability and color contrast.
- Status indicators and important notifications.
- Overall visual consistency.

Remember that the theme used when designing the Employee Portal may not be the theme selected by the end user.

**A well-designed Employee Portal should provide a consistent, readable, and accessible experience across all three supported themes.**
