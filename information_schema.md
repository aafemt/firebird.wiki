# List of views in INFORMATION_SCHEMA

| Name | Usage
|-----|-----|
| [information_schema_catalog_name](information_schema_fields#information_schema_catalog_name) | a table that always contains one row and one column containing the name of the database |
| [administrable_role_​authorizations](information_schema_fields#administrable_role_authorizations) | list of roles that the current user has admin option for |
| [applicable_roles](information_schema_fields#applicable_roles) | list of roles the the current user can use |
| [attributes](information_schema_fields#attributes) | list of attributes of composite data types |
| [character_sets](information_schema_fields#character_sets) | list of characters set |
| [check_constraint_routine_usage](information_schema_fields#check_constraint_routine_usage) | identifies routines used by check constraints |
| [check_constraints](information_schema_fields#check_constraints) | list of check constraints |
| [collations](information_schema_fields#collations) | list of collations |
| [collation_character_set_​applicability](information_schema_fields#collation_character_set_​applicability) | identifies which character set collations are applied to |
| [column_column_usage](information_schema_fields#column_column_usage) | list of fields used by calculated fields |
| [column_domain_usage](information_schema_fields#column_domain_usage) | identifies usage of domains by fields in tables and views |
| [column_options](information_schema_fields#column_options) | options defined for foreign table columns |
| [column_privileges](information_schema_fields#column_privileges) | list of columns which current user is granted access to |
| [column_udt_usage](information_schema_fields#column_udt_usage) | list of columns using user-defined types owned by the current user |
| [columns](information_schema_fields#columns) | list of all columns in tables and views |
| [constraint_column_usage](information_schema_fields#constraint_column_usage) | list of columns used in any constraint |
| [constraint_table_usage](information_schema_fields#constraint_table_usage) | list of tables used in any constraint |
| [data_type_privileges](information_schema_fields#data_type_privileges) | list of data type descriptors which current user has some privileges to |
| [domain_constraints](information_schema_fields#domain_constraints) | list of constraints on domains |
| [domain_udt_usage](information_schema_fields#domain_udt_usage) | list of domains based on user-defined types |
| [domains](information_schema_fields#domains) | list of all domains |
| [element_types](information_schema_fields#element_types) | description of arrays' elements |
| [enabled_roles](information_schema_fields#enabled_roles) | list of currently active roles for the current user |
| [foreign_data_wrapper_options](information_schema_fields#foreign_data_wrapper_options) | list of options defined for foreign data wrappers |
| [foreign_data_wrappers](information_schema_fields#foreign_data_wrappers) | list of foreign data wrappers |
| [foreign_server_options](information_schema_fields#foreign_server_options) | list of options defined for foreign servers |
| [foreign_servers](information_schema_fields#foreign_servers) | list of foreign servers |
| [foreign_table_options](information_schema_fields#foreign_table_options) | list of options defined for foreign tables |
| [key_column_usage](information_schema_fields#key_column_usage) | list of columns that are restricted by unique, primary or foreign key, but not check constraints |
| [parameters](information_schema_fields#parameters) | list of parameters for all functions |
| [referential_constraints](information_schema_fields#referential_constraints) | list of foreign keys |
| [role_column_grants](information_schema_fields#role_column_grants) | list of all privileges granted on colums where the grantor or grantee is a currently enabled role |
| [role_routine_grants](information_schema_fields#role_routine_grants) | list of all privileges granted on routines where the grantor or grantee is a currently enabled role |
| [role_table_grants](information_schema_fields#role_table_grants) | list of all privileges  granted on tables or views where the grantor or grantee is a currently enabled role |
| [role_udt_grants](information_schema_fields#role_udt_grants) | list of all privileges granted on user-defined type where the grantor or grantee is a currently enabled role |
| [role_usage_grants](information_schema_fields#role_usage_grants) | list of all USAGE privileges where the grantor or grantee is a currently enabled role |
| [routine_columns](information_schema_fields#routine_columns) | list of columns returned by table-value functions (MS only) |
| [routine_column_usage](information_schema_fields#routine_column_usage) | list of columns used by routines |
| [routine_privileges](information_schema_fields#routine_privileges) | list of privileges granted on routines |
| [routine_routine_usage](information_schema_fields#routine_routine_usage) | list of routines that are used by other routines |
| [routine_sequence_usage](information_schema_fields#routine_sequence_usage) | list of sequences used by routines |
| [routine_table_usage](information_schema_fields#routine_table_usage) | list of tables used by routines |
| [routines](information_schema_fields#routines) | list of all routines |
| [schemata](information_schema_fields#schemata) | list of all schemas |
| [sequences](information_schema_fields#sequences) | list of all sequences |
| [sql_features](information_schema_fields#sql_features) | list of supported standard ANSI SQL features |
| [sql_implementation_info](information_schema_fields#sql_implementation_info) | information about implementation defined aspects |
| [sql_parts](information_schema_fields#sql_parts) | information about supported parts of ANSI SQL standard |
| [sql_sizing](information_schema_fields#sql_sizing) | information about limits and maximums values |
| [table_constraints](information_schema_fields#table_constraints) | list of all tables' constraints |
| [table_privileges](information_schema_fields#table_privileges) | list of privileges granted on tables and views |
| [tables](information_schema_fields#tables) | list of all tables and views |
| [transforms](information_schema_fields#transforms) | list of transforms |
| [triggered_update_columns](information_schema_fields#triggered_update_columns) | list of columns specified in UPDATE OF clause of triggers |
| [triggers](information_schema_fields#triggers) | list of all triggers |
| [udt_privileges](information_schema_fields#udt_privileges) | list of USAGE privileges granted to user-defined types |
| [usage_privileges](information_schema_fields#usage_privileges) | list of all USAGE privileges |
| [user_defined_types](information_schema_fields#user_defined_types) | list of all user-defined types (not domains) |
| [user_mapping_options](information_schema_fields#user_mapping_options) | list of all options defined for user mapping |
| [user_mappings](information_schema_fields#user_mappings) | list of all user mappings |
| [view_column_usage](information_schema_fields#view_column_usage) | list of all columns used in the query expression of a view |
| [view_routine_usage](information_schema_fields#view_routine_usage) | list of all routines used in the query expression of a view |
| [view_table_usage](information_schema_fields#view_table_usage) | list of all tables used in the query expression of a view |
| [views](information_schema_fields#views) | list of all views |
