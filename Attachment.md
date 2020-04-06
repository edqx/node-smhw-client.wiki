# Attachment
Represents an attachment.

## Properties
### `.client` ([Client](https://github.com/edqx/node-smhw-client/wiki/Client))
The client that initiated the object

### `.id` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
The unique ID of the attachment.

### `.content_type` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
The type of content that the attachment contains.

### `.filename` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
The name of the attachment file.

### `.file_size` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
The size of the file in bytes.

### `.user_id` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
The ID of the user that created the attachment.

### `.file_url` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
The URL where the file is hosted.

### `.preview_url` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
The URL of the file preview, if available.

### `.third_party_provider` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
The name of the third party who provided the file, if available.

### `.third_party_shared_link` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
The link to the third party hosted file.

### `.created_timestamp` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
The timestamp when the attachment was first created.

### `.updated_timestamp` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
The timestamp when the attachment was last updated.

### `.is_previewable` ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
Whether the attachment is previewable or not.

### `.for_logged_in_only` ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
Whether the attachment can be viewed by only those logged in or not.