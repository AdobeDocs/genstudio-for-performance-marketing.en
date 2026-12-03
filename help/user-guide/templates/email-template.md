---
title: Email Template Guidelines
description: Follow best practices when using email templates with Adobe GenStudio for Performance Marketing.
level: Intermediate
role: Developer, User
feature: Media Templates
exl-id: 8b1e8d32-5a23-45ce-a2d4-ae6de3698c45
TQID: 'https://experienceleague.adobe.com/v8DZ2ubNwArTNws12FxsJKNbGbsRB-f0IJk39Y3PgXU'
product_v2:
  - id: c4f2e613-b6a1-4be6-b2fc-6021190d498d
    internal-label: GenStudio for Performance Marketing
feature_v2:
  - id: bffd9bc2-7f41-4bf6-9f08-f14cbd37afd7
    internal-label: Campaigns
  - id: cd5564d5-2a4e-4a5a-8064-57a804f6fd3a
    internal-label: Create
  - id: f71bd2fc-e9ca-4cb6-8088-82e250211e32
    internal-label: Guidelines
  - id: c5a86ad9-9158-4ab1-a7ea-9e29985087b8
    internal-label: Content lifecycle
subfeature_v2:
  - id: e65b668e-f73f-400b-be97-cb6a0ed5e208
    internal-label: Media templates
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
---
# Email template guidelines

A marketing email template serves as the foundation for visually engaging and responsive email campaigns. In general, HTML templates allow you to control the layout, typography, colors, and imagery to align with your brand guidelines. When preparing your template for use in GenStudio for Performance Marketing, use semantic HTML and inline CSS for styling, and avoid scripts or external dependencies. Well-structured HTML templates can enhance the recipient's experience and improve deliverability and engagement rates.

Follow these design best practices when customizing email templates to work with GenStudio for Performance Marketing:

- Use Adobe or Google fonts
- Use clean and responsive HTML and inline CSS
- Do **not** use JavaScript
- Do **not** use fixed width in body or container
- Do **not** use base64 encoding for images because it can significantly increase the template size
- The maximum HTML file size is 102 KB

## Recognized field names

When you customize your email template, use content placeholders for the following required fields:

- `headline`
- `sub_headline`
- `body`
- `cta`
- `image` (selected from Content JPEG, PNG, or GIF)

GenStudio for Performance Marketing automatically generates the following fields. Rich text is not enabled. You don't have to apply content placeholders for:

- `pre_header`
- `subject`

The maximum fields allowed in a template are 20. See [Content placeholders](/help/user-guide/templates/customize-template.md#content-placeholders) to understand more about using field names in templates.

## Multi-section email

_Sections_ allow you to organize content into distinct groups, supporting more complex layouts. In GenStudio for Performance Marketing, you can define each section using a group naming convention. See [Customize template sections](/help/user-guide/templates/customize-template.md#sections-or-groups).

Multi-section templates can have 0, 2, or 3 sections:

- A basic template (zero sections) can generate a single set of template elements, which doesn't require the group naming convention.
- A complex template (multiple sections) can generate up to three sets of template elements, which requires you to adhere to the group naming convention: `<groupname_fieldname>`. 
- When using multiple sections, any elements left standalone, outside of a section, will not be populated.

Here are examples of field names, using the group naming convention, for two sections:

- In section 1:`pod1_headline`, `pod1_body`, `pod1_cta`
- In section 2:`pod2_headline`, `pod2_body`, `pod2_cta`

## Template examples

+++Example: Email template with one section

Here is a basic example of an HTML email template with one section. The `<head>` includes simple inline CSS for styling, a `meta` description tag for the preheader (`pre_header`), and the `<body>` uses content placeholders such as `headline`, `sub_headline`, `body`, `cta`, and `image` with link. These placeholders allow GenStudio for Performance Marketing to inject dynamic content during email generation.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Marketing Email</title>
        <style>
            /* Border-box so width:100% includes padding and fits the HTML canvas viewport. */
            html {
                box-sizing: border-box;
                max-width: 100%;
            }
            *,
            *::before,
            *::after {
                box-sizing: inherit;
            }
            body {
                margin: 0;
                max-width: 100%;
                overflow-x: hidden;
            }
            .container {
                width: 100%;
                max-width: 100%;
                padding: 20px;
                font-family: Arial, sans-serif;
            }
            .container h1,
            .container h2,
            .container p {
                overflow-wrap: break-word;
                word-break: break-word;
            }
            .cta-button {
                display: inline-block;
                max-width: 100%;
                box-sizing: border-box;
                background-color: #fff;
                color: #000;
                border: 2px solid #000;
                padding: 10px 20px;
                text-decoration: none;
                font-family: 'Source Sans Pro', Arial, sans-serif;
                font-weight: 600;
                font-size: 14px;
                margin-top: 20px;
                text-align: center;
            }
        </style>
        <meta name="description" content="{{pre_header}}">
    </head>
    <body>
        <div class="container">
            <h1>{{headline}}</h1>
            <p>
                <a href="{{link}}">
                    <img alt="banner headline" src="{{image}}" width="600" height="600">
                </a>
            </p>
            <h2>{{sub_headline}}</h2>
            <p>{{body}}</p>
            <a href="#" class="cta-button">{{cta}}</a>
        </div>
    </body>
</html>
```

+++

+++Example: Email template with multiple sections

Here is the same HTML template in the example above, but with two more sections. The head contains inline CSS for styling a group. The body uses two groups with [content placeholders](#content-placeholders) using a prefix.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Adobe</title>
        <style>
            /* Border-box so width:100% includes padding and fits the HTML canvas viewport. */
            html {
                box-sizing: border-box;
                max-width: 100%;
            }
            *,
            *::before,
            *::after {
                box-sizing: inherit;
            }
            body {
                margin: 0;
                max-width: 100%;
                overflow-x: hidden;
            }
            .container {
                width: 100%;
                max-width: 100%;
                padding: 20px;
                font-family: Arial, sans-serif;
            }
            .container h1,
            .container h2,
            .container p {
                overflow-wrap: break-word;
                word-break: break-word;
            }
            .pod {
                background-color: #f8f8f8;
                margin: 10px;
                padding: 20px;
                border-radius: 5px;
            }
            .pod h2 {
                color: #333;
            }
            .pod p {
                color: #666;
            }
            .cta-button {
                display: inline-block;
                max-width: 100%;
                box-sizing: border-box;
                background-color: #fff; /* Background color to white */
                color: #000; /* Text color to black */
                border: 2px solid #000; /* Border color to black */
                padding: 10px 20px;
                text-decoration: none;
                font-family: 'Source Sans Pro', Arial, sans-serif;
                font-weight: 600; /* Semibold */
                font-size: 14px;
                margin-top: 20px;
                text-align: center;
            }
        </style>
        <meta name="description" content="{{pre_header}}">
    </head>
    <body>
        <div class="container">
            <!-- Pod1 -->
            <div class="pod">
                <h2>{{pod1_headline}}</h2>
                <p><img alt="pic1" src="{{pod1_image}}" width="200" height="200" border="0"></p>
                <p>{{pod1_body}}</p>
            </div>
            <!-- End of Pod1 -->
            <!-- Pod2 -->
            <div class="pod">
                <h2>{{pod2_headline}}</h2>
                <p><img alt="pic2" src="{{pod2_image}}" width="200" height="200" border="0"></p>
                <p>{{pod2_body}}</p>
            </div>
            <!-- End of Pod2 -->
            <a href="#" class="cta-button">{{cta}}</a>
        </div>
    </body>
</html>
```

+++
