# (Optional) Chapter 12:  Advanced Techniques - Friend Relationships

When you have finished this exercise, you are able to:

- Create a friend relationship between classes and exchange data between the related classes.

(Note, that the friend concept is mostly only used in large projects with a complex class structure which is thoroughly planned and where other solutions have been deeply discussed)

Solution:	ZCL_100_AGENCY ZCL_100_CONNECTION_LIST Z100_SPCS_MAIN_B

1	(advanced)
Use the singleton and the main program, you used in the previous exercise.
1-1	Expand the singleton class by a static table attribute mt_connections of a table type suitable to fill it with records from database table SPFLI
1-2	When the singleton is created, this table shall be filled with flight connections from the table SPFLI.
2	Build a class ZCL_##_AGENCY which has access to the singleton’s data via a friend relationship.
2-1	Define and implement the constructor for ZCL_##_AGENCY.
The constructor shall initialize the private instance attribute mv_name.
2-2	This class shall contain a public method get_connection.
2-2-1	Importing parameters:
•	iv_carrid:S_CARR_ID
•	iv_connid:S_CONN_ID
2-2-2	The method shall return a structure of type SPFLI.
2-2-3	the method shall be able to read the internal table form the friend related class.
If the record does not exist, an error message shall be printed to the screen.
3	Switch to your singleton class, add ZCL_##_AGENCY as a friend of your singleton.
4	Create an object of ZCL_##_AGENCY within your main program.
4-1	Call the method get_connection of ZCL_##_AGENCY and request one of the connections present within the SPFLI table.
(e.g. LH/0400)
