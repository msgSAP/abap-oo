# Global Class

    CLASS z_abapoo_main_03 DEFINITION
      PUBLIC
      FINAL
      CREATE PUBLIC .
    
      PUBLIC SECTION.
        INTERFACES if_oo_adt_classrun.
      PROTECTED SECTION.
      PRIVATE SECTION.
    ENDCLASS.
    
    
    
    CLASS Z_ABAPOO_MAIN_03 IMPLEMENTATION.
    
    
        METHOD if_oo_adt_classrun~main.

            DATA l_airplane TYPE REF TO lcl_airplane.
            DATA l_airplanes TYPE TABLE OF REF TO lcl_airplane.

            l_airplane = NEW lcl_airplane( ).
            APPEND l_airplane TO l_airplanes.

            l_airplane = NEW lcl_airplane( ).
            APPEND l_airplane TO l_airplanes.

            l_airplane = NEW lcl_airplane( ).
            APPEND l_airplane TO l_airplanes.

            l_airplane = NEW lcl_airplane( ).
            APPEND l_airplane TO l_airplanes.

            " Another way to do this:
            " DO 4 TIMES.
            "     APPEND NEW lcl_airplane( ) TO l_airplanes.
            " ENDDO.

        ENDMETHOD.
    ENDCLASS.

# Local Types

    *"* use this source file for the definition and implementation of
    *"* local helper classes, interface definitions and type
    *"* declarations
    CLASS lcl_airplane DEFINITION.
    
      PUBLIC SECTION.
        METHODS set_attributes
          IMPORTING
            im_name      TYPE string
            im_planetype TYPE /dmo/plane_type_id.
    
        METHODS display_attributes
          IMPORTING im_out TYPE REF TO if_oo_adt_classrun_out.
    
        CLASS-METHODS display_number_of_airplanes
          IMPORTING im_out TYPE REF TO if_oo_adt_classrun_out.
    
    
      PROTECTED SECTION.
    
      PRIVATE SECTION.
        DATA name TYPE string.
        DATA planetype TYPE /dmo/plane_type_id.
    
        CLASS-DATA number_of_airplanes TYPE i.
    
    ENDCLASS.
    
    CLASS lcl_airplane IMPLEMENTATION.
    
      METHOD set_attributes.
        name = im_name.
        planetype = im_planetype.
    
        number_of_airplanes = number_of_airplanes + 1.
      ENDMETHOD.
    
      METHOD display_attributes.
      ENDMETHOD.
    
      METHOD display_number_of_airplanes.
      ENDMETHOD.
    
    ENDCLASS.
