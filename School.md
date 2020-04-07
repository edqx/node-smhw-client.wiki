# School
Represents a school.

**extends [SchoolIncomplete](https://github.com/edqx/node-smhw-client/wiki/SchoolIncomplete)**
## Properties
`.description` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
The description of the school.

`.school_type` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
The type of school.

`.created_timestamp` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
The timestamp when the school was created.

`.updated_timestamp` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
The timestamp when the school was last updated.

`.contact_info` ([ContactInfo](https://github.com/edqx/node-smhw-client/wiki/ContactInfo))
The contact information for the scchool.

`.logo_url` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
The file URL for the school logo.

`.logo_name` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
The name of the school logo.

`.banner_url` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
The file URL for the school banner.

`.banner_name` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
The name of the school banner.

`.premium_features` ([Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object))
Whether or not certain premium features are active.
* `.extended_notice_board` ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
* `.welfare_notes` ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
* `.white_label_enabled` ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
* `.custom_theme_enabled` ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))

`.prospectus_url` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
The URL for the school prospectus.

`.prospectus_name` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
The name of the school prospectus.

`.native_apps_task_advert` ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
Whether or not the school has native application task adverts. (???)

`.homepage_zones` ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
Whether or not the school has homepage zones. (???)

`.homepage_active` ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
Whether or not the school's homepage is active. (???)

`.homepage_background` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
The background of the school's homepage. (???)

`.student_zone_root_id` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
The ID of the student zone root.

`.school_zone_root_id` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
The ID of the school zone root.

`.parent_zone_root_id` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
The ID of the parent zone root.

`.links` ([Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object))
An array of links to get more information about the school.

`.book_store` ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
Whether or not the school has a book store.

`.colllins_settings` ([Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object))
Settings for collins. (???)

`.active` ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
Whether or not the school is active <sub>[1]</sub>.

`.google_tts` ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
Whether or not the school uses google text-to-speech.

`.new_dashboard_enabled` ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
Whether or not the school has the new dashboard enabled.

`.share_kudos_comments_enabled` ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
Whether or not the school shares comments from kudos.

`.only_positive_kudos_enabled` ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
Whether or not the school only has positive kudos. (???)

`.new_students_list_enabled` ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
Whether or not the school has a list to see new students. (???)

***
**[1]** `.active` is always `true` if the object is complete.