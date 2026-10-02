# List of fields in each information schema views

### information_schema_catalog_name
| Name | Usage |
|---|---|
| catalog_name | name of the database |

### administrable_role_​authorizations
| Name | Usage |
|---|---|
| grantee | name of user who granted this role to the current user |
| role_name | name of the role |
| is_grantable | whether the current user can grant this role to others |

### applicable_roles
| Name | Usage |
|---|---|
| grantee | name of user who granted this role to the current user |
| role_name | name of the role |
| is_grantable | whether the current user can grant this role to others |

### attributes
| Name | Usage |
|---|---|
| udt_catalog | name of the database containing the definition of the type |
| udt_schema | name of schema containing the definition of the type |
| udt_name | name of the type |
| attribute_name | name of the attribute |
| ordinal_position | position of the attribute within the datatype definition |
| attribute_default | default value of the attribute |
| is_nullable | whether the attribute is nullable |
| data_type | datatype of the attribute |
| character_maximum_length | for string types maximum length in characters |
| character_octet_length | for string type maximum length in bytes |
| character_set_catalog | for character types the name of the database where the character set is defined |
| character_set_schema | for character types the name of the schema where the character set is defined |
| character_set_name | for character types the name of the character set |
| collation_catalog | name of the database where the collation is defined |
| collation_schema | name of the schema where the collation is defined |
| collation_name | name of the collation |
| numeric_precision | for numeric types the number of significant digits of the attribute |
| numeric_precision_radix | for numeric types indicates the base used for precision and scale |
| numeric_scale | for numeric types the number of digits right to decimal point |
| datetime_precision | for time and timestamp types the number of digits in fractions of second |
| interval_type | for interval types contains interval specification |
| interval_precision | for interval types the number of digits in fractions of second |
| attribute_udt_catalog | name of the database containing definition of the attribute datatype |
| attribute_udt_schema | name of the schema containing definition of the attribute datatype |
| attribute_udt_name | name of the datatype of the attribute |
| scope_catalog | ??? |
| scope_schema | ??? |
| scope_name | ??? |
| maximum_cardinality | ??? |
| dtd_identifier | some kind of datatype identifier |
| is_derived_reference_attribute | ??? |

### character_sets
| Name | Usage |
|---|---|
| character_set_catalog | name of database containing the definition of the character set |
| character_set_schema | name of schema containing the definition of the character set |
| character_set_name | name of the character set |
| character_repertoire | name of repertoire of the character set |
| form_of_use | encoding of the repertoire |
| default_collate_catalog | name of database containing default collation of the character set |
| default_collate_schema | name of schema containing default collation of the character set |
| default_collate_name | name of default collation of the character set |

### check_constraint_routine_usage
| Name | Usage |
|---|---|
| constraint_catalog | name of database containing the constraint |
| constraint_schema | name of schema containing the constraint |
| constraint_name | name of constraint |
| specific_catalog | name of database containing the function |
| specific_schema | name of schema containing the function |
| specific_name | specific name of the function |

### check_constraints
| Name | Usage |
|---|---|
| constraint_catalog | name of database containing the constraint |
| constraint_schema | name of schema containing the constraint |
| constraint_name | name of the constraint |
| check_clause | the check expression |

### collations
| Name | Usage |
|---|---|
| collation_catalog | name of database containing the collation |
| collation_schema | name of schema containing the collation |
| collation_name | name of the collation |
| pad_attribute | PAD SPACE or NO PAD |

### collation_character_set_​applicability
| Name | Usage |
|---|---|
| collation_catalog | name of database containing the collation |
| collation_schema | name of schema containing the collation |
| collation_name | name of the collation |
| character_set_catalog | name of database containing the character set |
| character_set_schema | name of schema containing the character set |
| character_set_name | name of the character set |

### column_column_usage
| Name | Usage |
|---|---|
| table_catalog | name of database containing the table |
| table_schema | name of schema containing the table |
| table_name | name of the table |
| column_name | name of base field the calculated field depends on |
| dependent_column | name of the calculated field |

### column_domain_usage
| Name | Usage |
|---|---|
| domain_catalog | name of database containing the domain |
| domain_schema | name of schema containing the domain |
| domain_name | name of the domain |
| table_catalog | name of database containing the domain |
| table_schema | name of schema containing the domain |
| table_name | name of the table |
| column_name | name of the column |

### column_options
| Name | Usage |
|---|---|
| table_catalog | name of database containing the foreign table |
| table_schema | name of schema containing the foreign table |
| table_name | name of the foreign table |
| column_name | name of the column |
| option_name | name of the option |
| option_value | value of the option |

### column_privileges
| Name | Usage |
|---|---|
| grantor | name of user that granted the privilege |
| grantee | name of user or role that the privilege was granted to |
| table_catalog | name of database containing the table |
| table_schema | name of schema containing the table |
| table_name | name of the table that the column belongs to |
| column_name | name of the column |
| privilege_type | type of the privilege |
| is_grantable | if the user can grant that privilege to others |

### column_udt_usage
| Name | Usage |
|---|---|
| udt_catalog | name of database containing the user-defined type |
| udt_schema| name of schema containing the user-defined type |
| udt_name | name of the user-defined type |
| table_catalog | name of database containing the table |
| table_schema | name of schema containing the table |
| table_name | name of the table |
| column_name | name of the column |

### columns
| Name | Usage |
|---|---|
| table_catalog | name of database containing the table |
| table_schema | name of schema containing the table |
| table_name | name of the table |
| column_name | name of the column |
| ordinal_position | position of the column in the table |
| column_default | default expression of the column |
| is_nullable | YES if column can contain NULL, NO otherwise |
| data_type | datatype of the column |
| character_maximum_length | maximum possible length in characters for character types |
| character_octet_length | maximum possible length in bytes for character types |
| numeric_precision | for numeric types the number of significant digits of the column |
| numeric_precision_radix | for numeric types indicates the base used for precision and scale |
| numeric_scale | for numeric types the number of digits right to decimal point |
| datetime_precision | for time and timestamp types the number of digits in fractions of second |
| interval_type | for interval types contains interval specification |
| interval_precision | for interval types the number of digits in fractions of second |
| character_set_catalog | for character types the name of the database where the character set is defined |
| character_set_schema | for character types the name of the schema where the character set is defined |
| character_set_name | for character types the name of the character set |
| collation_catalog | name of the database where the collation is defined |
| collation_schema | name of the schema where the collation is defined |
| collation_name | name of the collation |
| domain_catalog | name of database containing the domain of the column (if any) |
| domain_schema | name of schema containing the domain |
| domain_name | name of the domain |
| udt_catalog | name of database containing definition of the user-defined type of the column (if any) |
| udt_schema| name of schema containing the user-defined type |
| udt_name | name of the user-defined type |
| scope_catalog | ??? |
| scope_schema | ??? |
| scope_name | ??? |
| maximum_cardinality | ??? |
| dtd_identifier | some kind of datatype identifier |
| is_self_referencing | ??? |
| is_identity | YES for identity columns, NO otherwise |
| identity_generation | for identity columns ALWAYS or BY DEFAULT |
| identity_start | starting value for identity columns |
| identity_increment | increment for identity columns |
| identity_maximum | maximum value for identity columns |
| identity_minimum | minimum value for identity columns |
| identity_cycle | YES if identity value cycles |
| is_generated | ALWAYS or NEVER for generated columns |
| generation_expression | expression for generated columns |
| is_updatable | YES of the column is updatable |

### constraint_column_usage
| Name | Usage |
|---|---|
| table_catalog | name of database containing the table |
| table_schema | name of schema containing the table |
| table_name | name of the table |
| column_name | name of the column |
| constraint_catalog | name of database containing the constraint |
| constraint_schema | name of schema containing the constraint |
| constraint_name | name of constraint |

### constraint_table_usage
| Name | Usage |
|---|---|
| table_catalog | name of database containing the table |
| table_schema | name of schema containing the table |
| table_name | name of the table |
| constraint_catalog | name of database containing the constraint |
| constraint_schema | name of schema containing the constraint |
| constraint_name | name of constraint |

### data_type_privileges
| Name | Usage |
|---|---|
| object_catalog | name of database containing the described object |
| object_schema | name of schema containing the described object |
| object_name | name of the described object |
| object_type | type of the object (TABLE, DOMAIN, ROUTINE, etc.) |
| dtd_identifier | identifier of the data type |


### domain_constraints
| Name | Usage |
|---|---|
| constraint_catalog | name of database containing the constraint |
| constraint_schema | name of schema containing the constraint |
| constraint_name | name of constraint |
| domain_catalog | name of database containing the domain |
| domain_schema | name of schema containing the domain |
| domain_name | name of the domain |
| is_deferrable | YES if the contraint is deferrable |
| initially_deferred | YES if the constraint is deferred by default |

### domain_udt_usage
| Name | Usage |
|---|---|
| udt_catalog | name of database containing definition of the user-defined type of the column (if any) |
| udt_schema| name of schema containing the user-defined type |
| udt_name | name of the user-defined type |
| domain_catalog | name of database containing the domain |
| domain_schema | name of schema containing the domain |
| domain_name | name of the domain |

### domains
| Name | Usage |
|---|---|
| domain_catalog | name of database containing the domain |
| domain_schema | name of schema containing the domain |
| domain_name | name of the domain |
| data_type | name of datatype of the domain |
| character_maximum_length | maximum possible length in characters for character types |
| character_octet_length | maximum possible length in bytes for character types |
| character_set_catalog | for character types the name of the database where the character set is defined |
| character_set_schema | for character types the name of the schema where the character set is defined |
| character_set_name | for character types the name of the character set |
| collation_catalog | name of the database where the collation is defined |
| collation_schema | name of the schema where the collation is defined |
| collation_name | name of the collation |
| numeric_precision | for numeric types the number of significant digits of the column |
| numeric_precision_radix | for numeric types indicates the base used for precision and scale |
| numeric_scale | for numeric types the number of digits right to decimal point |
| datetime_precision | for time and timestamp types the number of digits in fractions of second |
| interval_type | for interval types contains interval specification |
| interval_precision | for interval types the number of digits in fractions of second |
| domain_default | default expression for the domain |
| udt_catalog | name of database containing the user-defined type of the domain |
| udt_schema| name of schema containing the user-defined type |
| udt_name | name of the user-defined type |
| scope_catalog | ??? |
| scope_schema | ??? |
| scope_name | ??? |
| maximum_cardinality | ??? |
| dtd_identifier | some kind of datatype identifier |

### element_types
| Name | Usage |
|---|---|
| object_catalog | name of database containing the object using array |
| object_schema | name of schema containing the object |
| object_name | name of the object |
| object_type | type of the object (TABLE, DOMAIN, ROUTINE, etc.) |
| collection_type_identifier | datatype identifier of array object |
| data_type | name of datatype of the elements of the array |
| character_maximum_length | maximum possible length in characters for character types |
| character_octet_length | maximum possible length in bytes for character types |
| character_set_catalog | for character types the name of the database where the character set is defined |
| character_set_schema | for character types the name of the schema where the character set is defined |
| character_set_name | for character types the name of the character set |
| collation_catalog | name of the database where the collation is defined |
| collation_schema | name of the schema where the collation is defined |
| collation_name | name of the collation |
| numeric_precision | for numeric types the number of significant digits of the column |
| numeric_precision_radix | for numeric types indicates the base used for precision and scale |
| numeric_scale | for numeric types the number of digits right to decimal point |
| datetime_precision | for time and timestamp types the number of digits in fractions of second |
| interval_type | for interval types contains interval specification |
| interval_precision | for interval types the number of digits in fractions of second |
| udt_catalog | name of database containing the user-defined type |
| udt_schema| name of schema containing the user-defined type |
| udt_name | name of the user-defined type |
| scope_catalog | ??? |
| scope_schema | ??? |
| scope_name | ??? |
| maximum_cardinality | ??? |
| dtd_identifier | datatype identifier of the array's element |

### enabled_roles
| Name | Usage |
|---|---|
| role_name | name of a role |

### foreign_data_wrapper_options
| Name | Usage |
|---|---|
| foreign_data_wrapper_catalog | name of database containing definition of the foreign data wrapper |
| foreign_data_wrapper_name | name of the foreign data wrapper |
| option_name | name of the option |
| option_value | value of the option |

### foreign_data_wrappers
| Name | Usage |
|---|---|
| foreign_data_wrapper_catalog | name of database containing definition of the foreign data wrapper |
| foreign_data_wrapper_name | name of the foreign data wrapper |
| authorization_identifier | name of the owner of the foreign server |
| library_name | name of library that implementing the foreign data wrapper |
| foreign_data_wrapper_language | language used to implement the foreign data wrapper |

### foreign_server_options
| Name | Usage |
|---|---|
| foreign_server_catalog | name of database containing definition of the foreign server |
| foreign_server_name | name of the foreign server |
| option_name | name of the option |
| option_value | value of the option |

### foreign_servers
| Name | Usage |
|---|---|
| foreign_server_catalog | name of database containing definition of the foreign server |
| foreign_server_name | name of the foreign server |
| foreign_data_wrapper_catalog | name of database containing definition of the foreign data wrapper |
| foreign_data_wrapper_name | name of the foreign data wrapper |
| foreign_server_type | foreign server type information if specified |
| foreign_server_version | foreign server version information if specified |
| authorization_identifier | name of the owwner of the foreign server |

### foreign_table_options
| Name | Usage |
|---|---|
| foreign_table_catalog | name of database containing definition of the foreign table |
| foreign_table_schema | name of schema containing definition of the foreign table |
| foreign_table_name | name of the foreign table |
| option_name | name of the option |
| option_value | value of the option |

### key_column_usage
| Name | Usage |
|---|---|
| constraint_catalog | name of database containing the constraint |
| constraint_schema | name of schema containing the constraint |
| constraint_name | name of the constraint |
| table_catalog | name of database containing the table |
| table_schema | name of schema containing the table |
| table_name | name of the table |
| column_name | name of base field the calculated field depends on |
| ordinal_position | position of the column within the constraint key (starting at 1) |
| position_in_unique_constraint | for foreign key position of the referenced column |

### parameters
| Name | Usage |
|---|---|
| specific_catalog | name of database containing the function |
| specific_schema | name of schema containing the function |
| specific_name | specific name of the function |
| ordinal_position | position of the parameter (starting at 1) |
| parameter_mode | IN for input parameters, OUT for output parameters and INOUT for both |
| is_result | YES for function's result |
| as_locator | YES if declared as locator |
| parameter_name | name of the parameter |
| data_type | name of datatype of the parameter |
| character_maximum_length | maximum possible length in characters for character types |
| character_octet_length | maximum possible length in bytes for character types |
| character_set_catalog | for character types the name of the database where the character set is defined |
| character_set_schema | for character types the name of the schema where the character set is defined |
| character_set_name | for character types the name of the character set |
| collation_catalog | name of the database where the collation is defined |
| collation_schema | name of the schema where the collation is defined |
| collation_name | name of the collation |
| numeric_precision | for numeric types the number of significant digits of the column |
| numeric_precision_radix | for numeric types indicates the base used for precision and scale |
| numeric_scale | for numeric types the number of digits right to decimal point |
| datetime_precision | for time and timestamp types the number of digits in fractions of second |
| interval_type | for interval types contains interval specification |
| interval_precision | for interval types the number of digits in fractions of second |
| user_defined_type_catalog (udt_catalog in PG) | name of database containing the user-defined type |
| user_defined_type_schema (udt_schema in PG) | name of schema containing the user-defined type |
| user_defined_type_name (udt_name in PG) | name of the user-defined type |
| scope_catalog | ??? |
| scope_schema | ??? |
| scope_name | ??? |
| maximum_cardinality | ??? |
| dtd_identifier | datatype identifier of the array's element |
| parameter_default | default expression for the parameter |

### referential_constraints
| Name | Usage |
|---|---|
| constraint_catalog | name of database containing the constraint |
| constraint_schema | name of schema containing the constraint |
| constraint_name | name of the constraint |
| unique_constraint_catalog | name of database containing the unique constraint which the foreign constraint references |
| unique_constraint_schema | name of schema containing the unique constraint |
| unique_constraint_name | name of the unique constraint |
| match_option | match option of the constraint: FULL, PARTIAL or NONE |
| update_rule | update rule of the constraint: CASCADE, SET NULL, SET DEFAULT, RESTRICT, or NO ACTION |
| delete_rule | delete rule of the constraint |

### role_column_grants
| Name | Usage |
|---|---|
| grantor | name of user that granted the privilege |
| grantee | name of user or role that the privilege was granted to |
| table_catalog | name of database containing the table |
| table_schema | name of schema containing the table |
| table_name | name of the table that the column belongs to |
| column_name | name of the column |
| privilege_type | type of the privilege |
| is_grantable | if the user can grant that privilege to others |

### role_routine_grants
| Name | Usage |
|---|---|
| grantor | name of user that granted the privilege |
| grantee | name of user or role that the privilege was granted to |
| specific_catalog | name of database containing the routine |
| specific_schema | name of schema containing the routine |
| specific_name | specific name of the routine |
| routine_catalog | name of database containing the routine |
| routine_schema | name of schema containing the routine |
| routine_name | name of the routine |
| privilege_type | type of the privilege |
| is_grantable | if the user can grant that privilege to others |

### role_table_grants
| Name | Usage |
|---|---|
| grantor | name of user that granted the privilege |
| grantee | name of user or role that the privilege was granted to |
| table_catalog | name of database containing the table |
| table_schema | name of schema containing the table |
| table_name | name of the table |
| privilege_type | type of the privilege |
| is_grantable | if the user can grant that privilege to others |
| with_hierarchy | if the user has this privilege WITH HIERARCHY OPTION |

### role_udt_grants
| Name | Usage |
|---|---|
| grantor | name of user that granted the privilege |
| grantee | name of user or role that the privilege was granted to |
| udt_catalog | name of database containing the user-defined type |
| udt_schema| name of schema containing the user-defined type |
| udt_name | name of the user-defined type |
| privilege_type | type of the privilege |
| is_grantable | if the user can grant that privilege to others |

### role_usage_grants
| Name | Usage |
|---|---|
| grantor | name of user that granted the privilege |
| grantee | name of user or role that the privilege was granted to |
| object_catalog | name of database containing the object using array |
| object_schema | name of schema containing the object |
| object_name | name of the object |
| object_type | type of the object (TABLE, DOMAIN, ROUTINE, etc.) |
| privilege_type | always USAGE |
| is_grantable | if the user can grant that privilege to others |

### routine_columns
| Name | Usage |
|---|---|
| table_catalog | name of database containing the table-value function |
| table_schema | name of schema containing the table-value function |
| table_name | name of the table-value function |
| column_name | name of the column |
| ordinal_position | position of the column in the table |
| column_default | default expression of the column |
| is_nullable | YES if column can contain NULL, NO otherwise |
| data_type | datatype of the column |
| character_maximum_length | maximum possible length in characters for character types |
| character_octet_length | maximum possible length in bytes for character types |
| numeric_precision | for numeric types the number of significant digits of the column |
| numeric_precision_radix | for numeric types indicates the base used for precision and scale |
| numeric_scale | for numeric types the number of digits right to decimal point |
| datetime_precision | for time and timestamp types the number of digits in fractions of second |
| interval_type | for interval types contains interval specification |
| interval_precision | for interval types the number of digits in fractions of second |
| character_set_catalog | for character types the name of the database where the character set is defined |
| character_set_schema | for character types the name of the schema where the character set is defined |
| character_set_name | for character types the name of the character set |
| collation_catalog | name of the database where the collation is defined |
| collation_schema | name of the schema where the collation is defined |
| collation_name | name of the collation |
| domain_catalog | name of database containing the domain of the column (if any) |
| domain_schema | name of schema containing the domain |
| domain_name | name of the domain |

### routine_column_usage
| Name | Usage |
|---|---|
| specific_catalog | name of database containing the routine |
| specific_schema | name of schema containing the routine |
| specific_name | specific name of the routine |
| routine_catalog | name of database containing the routine |
| routine_schema | name of schema containing the routine |
| routine_name | name of the routine |
| table_catalog | name of database containing the table |
| table_schema | name of schema containing the table |
| table_name | name of the table that the column belongs to |
| column_name | name of the column |

### routine_privileges
| Name | Usage |
|---|---|
| grantor | name of user that granted the privilege |
| grantee | name of user or role that the privilege was granted to |
| specific_catalog | name of database containing the routine |
| specific_schema | name of schema containing the routine |
| specific_name | specific name of the routine |
| routine_catalog | name of database containing the routine |
| routine_schema | name of schema containing the routine |
| routine_name | name of the routine |
| privilege_type | type of the privilege |
| is_grantable | if the user can grant that privilege to others |

### routine_routine_usage
| Name | Usage |
|---|---|
| specific_catalog | name of database containing the using routine |
| specific_schema | name of schema containing the using routine |
| specific_name | specific name of the using routine |
| routine_catalog | name of database containing the used routine |
| routine_schema | name of schema containing the used routine |
| routine_name | name of the used routine |

### routine_sequence_usage
| Name | Usage |
|---|---|
| specific_catalog | name of database containing the routine |
| specific_schema | name of schema containing the routine |
| specific_name | specific name of the routine |
| routine_catalog | name of database containing the routine |
| routine_schema | name of schema containing the routine |
| routine_name | name of the routine |
| sequence_catalog | name of database containing the used sequence |
| sequence_schema | name of schema containing the used sequence |
| sequence_name | name of the used sequence |

### routine_table_usage
| Name | Usage |
|---|---|
| specific_catalog | name of database containing the routine |
| specific_schema | name of schema containing the routine |
| specific_name | specific name of the routine |
| routine_catalog | name of database containing the routine |
| routine_schema | name of schema containing the routine |
| routine_name | name of the routine |
| table_catalog | name of database containing the used table |
| table_schema | name of schema containing the used table |
| table_name | name of the used table |

### routines
| Name | Usage |
|---|---|
| specific_catalog | name of database containing the routine |
| specific_schema | name of schema containing the routine |
| specific_name | specific name of the routine |
| routine_catalog | name of database containing the routine |
| routine_schema | name of schema containing the routine |
| routine_name | name of the routine |
| routine_type | type of the routine (PROCEDURE, FUNCTION, etc)
| module_catalog | ??? |
| module_schema | ??? |
| module_name | ??? |
| udt_catalog | ??? |
| udt_schema| ??? |
| udt_name | ??? |
| data_type | name of the return datatype of the function (for user-defined types the type identifier is in type_udt_name field) |
| character_maximum_length | maximum possible length in characters for character types |
| character_octet_length | maximum possible length in bytes for character types |
| character_set_catalog | for character types the name of the database where the character set is defined |
| character_set_schema | for character types the name of the schema where the character set is defined |
| character_set_name | for character types the name of the character set |
| collation_catalog | name of the database where the collation is defined |
| collation_schema | name of the schema where the collation is defined |
| collation_name | name of the collation |
| numeric_precision | for numeric types the number of significant digits of the column |
| numeric_precision_radix | for numeric types indicates the base used for precision and scale |
| numeric_scale | for numeric types the number of digits right to decimal point |
| datetime_precision | for time and timestamp types the number of digits in fractions of second |
| interval_type | for interval types contains interval specification |
| interval_precision | for interval types the number of digits in fractions of second |
| type_udt_catalog | name of database containing the user-defined type |
| type_udt_schema| name of schema containing the user-defined type |
| type_udt_name | name of the user-defined type |
| scope_catalog | ??? |
| scope_schema | ??? |
| scope_name | ??? |
| maximum_cardinality | ??? |
| dtd_identifier | the return datatype identifier |
| routine_body | Type of function: SQL, EXTERNAL, etc |
| routine_definition | Text of routine body for SQL routines |
| external_name | name of function in external module |
| external_language | the language the external function is written in |
| parameter_style | Stype of the routine's parameters |
| is_deterministic | YES if the function is deterministic |
| sql_data_access | NONE - routine does not contain SQL, CONTAINS - routine contains SQL, READS - routine possibly read SQL data, MODIFIES - routine possibly modifies SQL data |
| is_null_call | if the function returns NULL on any argument is NULL |
| sql_path | ??? |
| schema_level_routine | YES if the routine belongs to a schema |
| max_dynamic_result_sets | maximum number of dynamic result sets returned by the routine |
| is_user_defined_cast | YES if the routine is user-specific CAST routine |
| is_implicitly_invocable | YES if the routine can be implicitly invoked |
| security_type | INVOKER or DEFINER depending on applied privileges |
| to_sql_specific_catalog | ??? |
| to_sql_specific_schema | ??? |
| to_sql_specific_name | ??? |
| as_locator | ??? |
| created | timestamp of creation |
| last_altered | timestamp of last modification |
| new_savepoint_level | ??? |
| is_udt_dependent | ??? |
| result_cast_from_data_type | ??? |
| result_cast_as_locator | ??? |
| result_cast_char_max_length | ??? |
| result_cast_char_octet_length | ??? |
| result_cast_char_set_catalog | ??? |
| result_cast_char_set_schema | ??? |
| result_cast_char_set_name | ??? |
| result_cast_collation_catalog | ??? |
| result_cast_collation_schema | ??? |
| result_cast_collation_name | ??? |
| result_cast_numeric_precision | ??? |
| result_cast_numeric_precision_radix | ??? |
| result_cast_numeric_scale | ??? |
| result_cast_datetime_precision | ??? |
| result_cast_interval_type | ??? |
| result_cast_interval_precision | ??? |
| result_cast_type_udt_catalog | ??? |
| result_cast_type_udt_schema | ??? |
| result_cast_type_udt_name | ??? |
| result_cast_scope_catalog | ??? |
| result_cast_scope_schema | ??? |
| result_cast_scope_name | ??? |
| result_cast_maximum_cardinality | ??? |
| result_cast_dtd_identifier | ??? |

### schemata
| Name | Usage |
|---|---|
| catalog_name | name of database ccontaining the schema |
| schema_name | name of the schema |
| schema_owner | name of the ownerr of the schema |
| default_character_set_catalog | name of database containing the default character set |
| default_character_set_schema | name of schema containing the default character set |
| default_character_set_name | name of the default character set |
| sql_path | ??? |

### sequences
| Name | Usage |
|---|---|
| sequence_catalog | name of database containing the sequence |
| sequence_schema | name of schema containing the sequence |
| sequence_name | name of the sequence |
| data_type | the data type of the sequence |
| numeric_precision | the number of significant digits of the column |
| numeric_precision_radix | the base used for precision and scale |
| numeric_scale | the number of digits right to decimal point |
| start_value | starting value of the sequence |
| minimum_value | minimum value of the sequence |
| maximum_value | maximum value of the sequence |
| increment | increment of the sequence |
| cycle_option | YES if the sequence cycles |
| declared_data_type | user-defined data type (MS only) |
| declared_data_precision | precision for the user-defined data type |
| declared_numeric_scale | scale for the user-defined data type |

### sql_features
| Name | Usage |
|---|---|
| feature_id | identified of the feature |
| feature_name | name of the feature |
| sub_feature_id | identifier of the subfeature |
| sub_feature_name | name of the subfeature |
| is_supported | YES if the feature is fully supported |
| is_verified_by | name of an authority that verified conformance |
| comments | possible comment |

### sql_implementation_info
| Name | Usage |
|---|---|
| implementation_info_id | identifier of the implementation info item |
| implementation_info_name | name of the implementation info item |
| integer_value | value of the implementation info item if it is integer |
| character_value | value of the implementation info item if it is a string |
| comments | possible comment |

### sql_parts
| Name | Usage |
|---|---|
| feature_id | identifier of the part |
| feature_name | name of the part |
| is_supported | YES if the part is supported |
| is_verified_by | name of an authority that verified conformance |
| comments | possible comment |

### sql_sizing
| Name | Usage |
|---|---|
| sizing_id | identifier of sizing item |
| sizing_name | name of sizing item |
| supported_value | value of sizing item, 0 if size is undefined and NULL if feature not supported |
| comments | possible comment |

### table_constraints
| Name | Usage |
|---|---|
| constraint_catalog | name of database containing the constraint |
| constraint_schema | name of schema containing the constraint |
| constraint_name | name of the constraint |
| table_catalog | name of database containing the table |
| table_schema | name of schema containing the table |
| table_name | name of the table |
| constraint_type | type of the constraint |
| is_deferrable | YES if the constraint is deferrable |
| initially_deferred | YES if the constraint is deferred by default |
| enforced | YES if the constraint is enforced |
| nulls_distinct | for UNIQUE constraint YES if the constraint treats NULLs as distinct |

### table_privileges
| Name | Usage |
|---|---|
| grantor | name of user that granted the privilege |
| grantee | name of user or role that the privilege was granted to |
| table_catalog | name of database containing the table |
| table_schema | name of schema containing the table |
| table_name | name of the table |
| privilege_type | type of the privilege |
| is_grantable | if the user can grant that privilege to others |
| with_hierarchy | if the user has this privilege WITH HIERARCHY OPTION |

### tables
| Name | Usage |
|---|---|
| table_catalog | name of database containing the table |
| table_schema | name of schema containing the table |
| table_name | name of the table |
| table_type | type of the table |
| self_referencing_column_name | ??? |
| reference_generation | ??? |
| user_defined_type_catalog | for typed table name of database containing the user-defined type |
| user_defined_type_schema | name of schema containing the user-defined type |
| user_defined_type_name | user-defined type name |
| is_insertable_into | YES if INSERT is allowed |
| is_typed | YES if the table is typed |
| commit_action | action of commit |

### transforms
| Name | Usage |
|---|---|
| udt_catalog | name of database containing the user-defined type the transform if for |
| udt_schema| name of schema containing the user-defined type |
| udt_name | name of the user-defined type |
| specific_catalog | name of database containing the function |
| specific_schema | name of schema containing the function |
| specific_name | specific name of the function |
| group_name | identifies group of the transform |
| transform_type | `FROM SQL` or `TO SQL` |

### triggered_update_columns
| Name | Usage |
|---|---|
| trigger_catalog | name of database containing the trigger |
| trigger_schema | name of schema containing the trigger |
| trigger_name | name of the trigger |
| event_object_catalog | name of database containing the table that the trigger is defined on |
| event_object_schema | name of schema containing the table |
| event_object_table | name of the table |
| event_object_column | name of the column |

### triggers
| Name | Usage |
|---|---|
| trigger_catalog | name of database containing the trigger |
| trigger_schema | name of schema containing the trigger |
| trigger_name | name of the trigger |
| event_manipulation | name of evetn that fires the trigger |
| event_object_catalog | name of database containing the table that the trigger is defined on |
| event_object_schema | name of schema containing the table |
| event_object_table | name of the table |
| action_order | firing order among the triggers with the same event_manipulation, action_timing, and action_orientation |
| action_condition | `WHEN` ccondition of the trigger |
| action_statement | action statement that is executed by the trigger |
| action_orientation | whether the trigger is fired for each ROW or STATEMENT |
| action_timing | time at which the trigger is fired |
| action_reference_old_table | name of the "old" transition table |
| action_reference_new_table | name of the "new" transition table |
| action_reference_old_row | name of the "old" row context |
| action_reference_new_row | name of the "new" row context |
| created | timestamp of the trigger's creation |

### udt_privileges
| Name | Usage |
|---|---|
| grantor | name of user that granted the privilege |
| grantee | name of user or role that the privilege was granted to |
| udt_catalog | name of database containing the user-defined type |
| udt_schema| name of schema containing the user-defined type |
| udt_name | name of the user-defined type |
| privilege_type | type of the privilege |
| is_grantable | if the user can grant that privilege to others |

### usage_privileges
| Name | Usage |
|---|---|
| grantor | name of user that granted the privilege |
| grantee | name of user or role that the privilege was granted to |
| object_catalog | name of database containing the object |
| object_schema | name of schema containing the object |
| object_name | name of the object |
| object_type | type of the object |
| privilege_type | always USAGE |
| is_grantable | if the user can grant that privilege to others |

### user_defined_types
| Name | Usage |
|---|---|
| user_defined_type_catalog | name of database containing the user-defined type |
| user_defined_type_schema | name of schema containing the user-defined type |
| user_defined_type_name | user-defined type name |
| user_defined_type_category | type of the user-defined type |
| is_instantiable | ??? |
| is_final | ??? |
| ordering_form | ??? |
| ordering_category | ??? |
| ordering_routine_catalog | ??? |
| ordering_routine_schema | ??? |
| ordering_routine_name | ??? |
| reference_type | ??? |
| data_type | ??? |
| character_maximum_length | maximum possible length in characters for character types |
| character_octet_length | maximum possible length in bytes for character types |
| character_set_catalog | for character types the name of the database where the character set is defined |
| character_set_schema | for character types the name of the schema where the character set is defined |
| character_set_name | for character types the name of the character set |
| collation_catalog | name of the database where the collation is defined |
| collation_schema | name of the schema where the collation is defined |
| collation_name | name of the collation |
| numeric_precision | for numeric types the number of significant digits of the column |
| numeric_precision_radix | for numeric types indicates the base used for precision and scale |
| numeric_scale | for numeric types the number of digits right to decimal point |
| datetime_precision | for time and timestamp types the number of digits in fractions of second |
| interval_type | for interval types contains interval specification |
| interval_precision | for interval types the number of digits in fractions of second |
| source_dtd_identifier | ??? |
| dtd_identifier | some kind of datatype identifier |

### user_mapping_options
| Name | Usage |
|---|---|
| authorization_identifier | name of the user being mapped |
| foreign_server_catalog | name of database where the foreign server is defined |
| foreign_server_name | name of the foreign server |
| option_name | name of the option |
| option_value | value of the option |

### user_mappings
| Name | Usage |
|---|---|
| authorization_identifier | name of the user being mapped |
| foreign_server_catalog | name of database where the foreign server is defined |
| foreign_server_name | name of the foreign server |

### view_column_usage
| Name | Usage |
|---|---|
| view_catalog | name of database containing the view |
| view_schema | name of schema containing the view |
| view_name | name of the view |
| table_catalog | name of database containing the table containing the used column |
| table_schema | name of schema containing the table |
| table_name | name of the table that the column belongs to |
| column_name | name of the column |

### view_routine_usage
| Name | Usage |
|---|---|
| table_catalog | name of database containing the view |
| table_schema | name of schema containing the view |
| table_name | name of the view |
| specific_catalog | name of database containing the function |
| specific_schema | name of schema containing the function |
| specific_name | specific name of the function |

### view_table_usage
| Name | Usage |
|---|---|
| view_catalog | name of database containing the view |
| view_schema | name of schema containing the view |
| view_name | name of the view |
| table_catalog | name of database containing the used table |
| table_schema | name of schema containing the table |
| table_name | name of the table that the column belongs to |

### views
| Name | Usage |
|---|---|
| table_catalog | name of database containing the view |
| table_schema | name of schema containing the view |
| table_name | name of the view |
| view_definition | query expression defining the view |
| check_option | whether the view has a `CHECK OPTION` defined |
| is_updatable | YES if the view allows UPDATE and DELETE |
| is_insertable_into | YES if the view allows INSERT |
| is_trigger_updatable | YES if the view has INSTEAD OF UPDATE trigger defined |
| is_trigger_deletable | YES if the view has INSTEAD OF DELETE trigger defined |
| is_trigger_insertable_into | YES if the view has INSTEAD OF UNSERT trigger defined |
