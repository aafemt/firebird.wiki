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
| specific_name |  name of function |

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
