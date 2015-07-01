## `inpsyde_mlp_init`
First entry for MultilingualPress. Runs before internal actions are registered.

Parameters:
* `Inpsyde_Property_List_Interface` `$plugin_data` Plugin data object.
* `wpdb` `$wpdb` Database object.

## `inpsyde_mlp_loaded`
Second entry for MultilingualPress. Runs after internal actions have been registered.

Parameters:
* `Inpsyde_Property_List_Interface` `$plugin_data` Plugin data object.
* `wpdb` `$wpdb` Database object.

## `mlp_and_wp_loaded`
Late loading event for MultilingualPress.

Parameters:
* `Inpsyde_Property_List_Interface` `$plugin_data` Plugin data object.
* `wpdb` `$wpdb` Database object.

## `mlp_before_post_synchronization`
Runs before the first `save_post` action is called in remote blogs.

Parameters:
* `array` `$save_context` Context of the to-be-saved post.
  * `int` `$soutce_blog` Source blog ID.
  * `WP_Post` `$source_post` Source post object.
  * `string` `$real_post_type` Post type of the _real_ post (in case we are saving a revision).
  * `int` `$real_post_id` Post ID of the _real_ post (in case we are saving a revision).

## `mlp_after_post_synchronization`
Runs after all save_post actions have been called in remote blogs.

Parameters:
* `array` `$save_context` Context of the to-be-saved post.
  * `int` `$soutce_blog` Source blog ID.
  * `WP_Post` `$source_post` Source post object.
  * `string` `$real_post_type` Post type of the _real_ post (in case we are saving a revision).
  * `int` `$real_post_id` Post ID of the _real_ post (in case we are saving a revision).

## `mlp_duplicated_blog`
Runs after successful blog duplication.

Parameters:
* `array` `$context` Blog duplication context.
  * `int` `$source_blog_id` Source blog ID.
  * `int` `$new_blog_id` New blog ID.

## `mlp_modules_save_fields`
Runs before the redirect. Process your fields in the `$_POST` superglobal here and then call `update_site_option()`.

Parameters:
* `array` `$_POST` The `$_POST` superglobal.

## `mlp_modules_add_fields_to_table`
Runs at the end of but still inside the features table.

Parameters: **n/a**

## `mlp_modules_add_fields`
Runs after the features table.

Parameters: **n/a**

## `mlp_reset_table_done`
Runs after having reset the database table.

Parameters:
* `Mlp_Db_Languages_Schema` `$table_schema` Languages table schema.
