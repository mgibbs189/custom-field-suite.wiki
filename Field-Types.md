# Text
Generates a single-line text field

* **Default Value**: Assign a default value, which appears before the first save

Returns: (string) The inputted text

# Textarea
Generates a multi-line text field

* **Default Value**: Assign a default value, which appears before the first save
* **Formatting**: Whether or not to automatically add newlines to the return value

Returns: (string) The inputted text

# WYSIWYG Editor
Generates a visual editor field

* **Formatting**: Whether to pass the value through WP's the_content filter ("Default" or "None")

Returns: (string) The formatted HTML content

# Date
Generates a single-line text field with a built-in datepicker widget

# Color
Generates a text field with a built-in color picker widget

# True / False
Generates a single checkbox, with optional descriptive text beside it

# Select
Generates either a single select dropdown, or a multi-select input field

# File Upload
Generates a file upload field, using the native WordPress uploader

# User
Generates a widget for selecting users. It includes drag-n-drop ordering capabilities.

# Relationship
Generates a widget for selecting other post type items. It includes drag-n-drop ordering capabilities.

# Loop
A loop field lets you create repeatable fields. E.g. a file upload field could be placed into a loop to create a gallery.