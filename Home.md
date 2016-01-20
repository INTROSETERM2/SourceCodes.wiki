Welcome to the SourceCodes wiki!

# # 3.1 Indentation
Proper and consistent indentation is important in producing easy to read and maintainable
programs. Indentation should be used to:

• Emphasize the body of a control statement such as a loop or a select statement
• Emphasize the body of a conditional statement

• Emphasize a new scope block

A minimum of 3 spaces shall be used to indent. Generally, indenting by three or four
spaces is considered to be adequate. Once the programmer chooses the number of spaces
to indent by, then it is important that this indentation amount be consistently applied
throughout the program. Tabs shall not be used for indentation purposes.

Examples:
/* Indentation used in a loop construct. Four spaces are used for
indentation. */

for ( int i = 0 ; i < number_of_employees ; ++i )
{
 total_wages += employee [ i ] . wages ;
}

// Indentation used in the body of a method.

package void get_vehicle_info ( )
{
 System.out.println ( “VIN: “ + vin ) ;
 System.out.println ( “Make: “ + make ) ;
 System.out.println ( “Model: “ + model ) ;
 System.out.println ( “Year: “ + year ) ;
}

/* Indentation used in a conditional statement. */

 IF ( IOS .NE. 0 )
 WRITE ( * , 10 ) IOS
 ENDIF
10 FORMAT ( “Error opening log file: “, I4 )

# 3.2 Inline Comments
Inline comments explaining the functioning of the subroutine or key aspects of the
algorithm shall be frequently used. See section 4.0 for guidance on the usage of inline
comments. 
