# End Points

## user_table
**GET**: GET requests will return all tables in the user schema
**POST**: POST requests will create a table based on the JSON string passed in through the table_post parameter.

	An example of the JSON string is:

"name": "API_TEST_TABLE",
		"cols": [
				{
					"name": "col_1",
					"type": "VARCHAR2",
					"size": 20,
					"notNull": false,
					"unique" : true
				},
				{
					"name": "col_2",
					"type": "NUMBER",
					"size": 20,
					"notNull": true,
					"unique": false
				},
				{
					"name": "col_3",
					"type": "int",
					"size": null,
					"notNull": false,
					"unique": true
				}
			],
		"primaryKey": {												"constraintName": "pk_table_1",									"s": [
																		"col_1",
					"col_2"
				]
		},
		"foreignKey":  [
				{
					"constraintName": "fk_table_1_col_2",
					"tableCol": "col_2",
					"refTable": "test_table_3",
					"refCol": "col_1",
					"deferrable": false
				},
				{
					"constraintName": "fk_table_1_col_3",
					"tableCol": "col_3",
					"refTable": "test_table_6",
					"refCol": "col_1",
					"deferrable": true
				}
		]
    }';

Ex. The following SQL statement is created from the following object passed into the API.

``CREATE TABLE David (``
			``David_1 VARCHAR2(67)  ,``
			``DAVID_3 VARCHAR2(56)  ,``
			``CONSTRAINT DAVID_PRIMARY_KEY PRIMARY KEY (David_1,DAVID_3),``
		``CONSTRAINT DAVID_FK_FK FOREIGN KEY (David_1) REFERENCES TEST_TABLE_10(COL_1) ``

``{"name":"David","cols":[{"name":"David_1","type":"VARCHAR2","notNull":false,"size":67,"unique":false},{"name":"DAVID_3","type":"VARCHAR2","notNull":false,"size":56,"unique":false}],"primaryKey":{"constraintName":"DAVID_PRIMARY_KEY","cols":["David_1","DAVID_3"]},"foreignKey":[{"constraintName":"DAVID_FK_FK","deferrable":false,"refTable":"TEST_TABLE_10","refCol":"COL_1","tableCol":"David_1"}]}``


***

## user_table_put_delete
**POST**: POST requests will drop the table that is named with the value in the table-name post parameter

***

## user_schema
**GET** OR **POST**: Will return all tables with columns in the user schema, along with those tables attached foreign key constraints, primary key constraints, and attached triggers.
Example Output:
	
{
    "USER_SCHEMA": [
        {
            "TABLE_NAME": "AIRCRAFTTYPES",
            "TABLE_COLS": [
                {
                    "COLUMN_NAME": "MODEL",
                    "DATA_TYPE": "VARCHAR2",
                    "DATA_LENGTH": "8"
                },
                {
                    "COLUMN_NAME": "ANAME",
                    "DATA_TYPE": "VARCHAR2",
                    "DATA_LENGTH": "20"
                },
                {
                    "COLUMN_NAME": "MACHSPEED",
                    "DATA_TYPE": "NUMBER",
                    "DATA_LENGTH": "22",
                    "DATA_PRECISION": "4",
                    "DATA_SCALE": "2"
                }
            ],
            "TABLE_PRIMARY_KEY": [
                "MODEL"
            ],
            "TABLE_FOREIGN_KEY": [],
            "TABLE_TRIGGERS": []
        }
        {
            "TABLE_NAME": "CHARTERS",
            "TABLE_COLS": [
                {
                    "COLUMN_NAME": "BOATNAME",
                    "DATA_TYPE": "VARCHAR2",
                    "DATA_LENGTH": "50"
                },
                {
                    "COLUMN_NAME": "PLANNEDDEPART",
                    "DATA_TYPE": "DATE",
                    "DATA_LENGTH": "7"
                },
                {
                    "COLUMN_NAME": "ACTUALDEPART",
                    "DATA_TYPE": "DATE",
                    "DATA_LENGTH": "7"
                },
                {
                    "COLUMN_NAME": "PLANNEDRETURN",
                    "DATA_TYPE": "DATE",
                    "DATA_LENGTH": "7"
                },
                {
                    "COLUMN_NAME": "ACTUALRETURN",
                    "DATA_TYPE": "DATE",
                    "DATA_LENGTH": "7"
                },
                {
                    "COLUMN_NAME": "RENTALFEE",
                    "DATA_TYPE": "NUMBER",
                    "DATA_LENGTH": "22",
                    "DATA_PRECISION": "19",
                    "DATA_SCALE": "4"
                },
                {
                    "COLUMN_NAME": "LATEFEE",
                    "DATA_TYPE": "NUMBER",
                    "DATA_LENGTH": "22",
                    "DATA_PRECISION": "19",
                    "DATA_SCALE": "4"
                },
                {
                    "COLUMN_NAME": "CUSTID",
                    "DATA_TYPE": "VARCHAR2",
                    "DATA_LENGTH": "5"
                }
            ],
            "TABLE_PRIMARY_KEY": [
                "BOATNAME",
                "PLANNEDDEPART"
            ],
            "TABLE_FOREIGN_KEY": [
                {
                    "CONSTRAINT_NAME": "CH_BOAT_NAME_2_FK",
                    "TABLE_NAME": "CHARTERS",
                    "COLUMN_NAME": "BOATNAME",
                    "REFERENCE_TABLE": "CHARTERS",
                    "REFERENCE_COLUMN": "BOATNAME",
                    "DEFERRABLE": "DEFERRABLE",
                    "DEFERRED": "DEFERRED",
                    "DELETE_RULE": "NO ACTION"
                },
                {
                    "CONSTRAINT_NAME": "CHARTERS_CUST_ID_FK_2",
                    "TABLE_NAME": "CHARTERS",
                    "COLUMN_NAME": "CUSTID",
                    "REFERENCE_TABLE": "CHARTERS",
                    "REFERENCE_COLUMN": "CUSTID",
                    "DEFERRABLE": "NOT DEFERRABLE",
                    "DEFERRED": "IMMEDIATE",
                    "DELETE_RULE": "NO ACTION"
                }
            ],
            "TABLE_TRIGGERS": [
                {
                    "TRIGGER_NAME": "CREATE_LATE_FEE_TRIGGER",
                    "TRIGGER_TYPE": "BEFORE EACH ROW",
                    "TRIGGERING_EVENT": "INSERT OR UPDATE",
                    "STATUS": "ENABLED",
                    "TRIGGER_BODY": "DECLARE\n\n v_Late_Fee NUMERIC (10,4) := 0;\n v_Tot_Rental_Fee NUMERIC (20, 4);\n v_Plnd_Return DATE;\n v_Plnd_Depart DATE;\n v_Actual_Return DATE;\n v_Date_Diff NUMBER (10);\n v_Daily_Rate NUMERIC (20,2);\n \nBEGIN\n\n   \n  :new.LateFee := 0;\n -- SELECT plannedreturn INTO v_Plnd_Return\n -- FROM charters;\n  \n -- SELECT planneddepart INTO v_Plnd_Depart\n -- FROM charters;\n  \n -- SELECT actualreturn INTO v_Actual_Return\n -- FROM charters;\n  \n -- SELECT rentalfee INTO v_Tot_Rental_Fee\n -- FROM charters;\n  \n  IF (:new.PlannedReturn - :new.PlannedDepart) > 0 THEN\n  v_Daily_Rate := (:new.rentalfee / (:new.PlannedReturn + 1 - :new.PlannedDepart));--(v_Plnd_Return - v_Plnd_Depart);\n  ELSE \n    v_Daily_Rate := :new.RentalFee;\n  END IF;\n  \n  \n  v_Date_Diff := (:new.ActualReturn - :new.PlannedReturn);\n  \n  \n  IF (v_Date_Diff > 0) THEN \n    :new.latefee := v_Date_Diff * (v_Daily_Rate * 2.00);\n  END IF;\n  \n  \n\nEND;"
                }
            ]
        }
]
}


***

## user_table_column
**GET**: Returns all column information for a specific table. The specific table is the name of the table passed in through the GET table-name parameter

***

## user_alter_table_column
**POST**: Adds a column to an existing column.
PARAMETERS
table-name: Name of which to add a column.
column-name: Name of the column to be added.
column-type: Data-type of column to be added.
column-size[optional]: Size of column to be added (Required only if specified type requires column length to be specified. Ex. Date does not require a size, but VARCHAR does).
not-null[optional]: Specifies not null constrain at column level
unique[optional]: Specifies unique constraint at column level


***

## user_alter_table_column_put_delete

**GET**: Emulates PUT request. Edits an existing column in table.
PARAMETERS
table-name: Name of which to edit a column.
column-name: Name of the column to be edited.
new-column-type: Data-type of column to be edited.
new-column-size[optional]: Size of column to be added (Required only if specified type requires column length to be specified. Ex. Date does not require a size, but VARCHAR does).
not-null[optional]: Specifies not null constrain at column level
unique[optional]: Specifies unique constraint at column level

**POST**: Emualtes DELETE request. Drops a column from a tale.

PARAMETERS
table-name: Name of table of which to drop column.
column-name: Name of column of which to drop.
