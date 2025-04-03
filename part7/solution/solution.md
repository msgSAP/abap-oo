# Global Class

    CLASS z_abapoo_main_07 DEFINITION
      PUBLIC
      FINAL
      CREATE PUBLIC .
    
      PUBLIC SECTION.
        INTERFACES if_oo_adt_classrun.
      PROTECTED SECTION.
      PRIVATE SECTION.
    ENDCLASS.
    
    
    
    CLASS Z_ABAPOO_MAIN_07 IMPLEMENTATION.
    
    
      METHOD if_oo_adt_classrun~main.
        DATA l_basic_airplane TYPE REF TO lcl_airplane.
        DATA l_cargo_plane TYPE REF TO lcl_cargo_plane.
        DATA l_passenger_plane TYPE REF TO lcl_passenger_plane.
    
        lcl_airplane=>display_number_of_airplanes( out ).
    
        l_basic_airplane = NEW #( im_name = 'Basic Plane' im_planetype = 'Boeing' ).
        l_basic_airplane->display_attributes( out ).
    
        l_cargo_plane = NEW #( im_name = 'Cargo Plane' im_planetype = 'Boeing' im_max_cargo = 1000 ).
        l_cargo_plane->display_attributes( out ).
    
        l_passenger_plane = NEW #( im_name = 'Passenger Plane' im_planetype = 'Airbus'  im_max_seats = 500 ).
        l_passenger_plane->display_attributes(  out ).
    
        lcl_airplane=>display_number_of_airplanes( out ).
    
      ENDMETHOD.
    ENDCLASS.

# Local Types

    *"* use this source file for the definition and implementation of
    *"* local helper classes, interface definitions and type
    *"* declarations
    CLASS lcl_airplane DEFINITION.
    
      PUBLIC SECTION.
        METHODS constructor
          IMPORTING
            im_name      TYPE string
            im_planetype TYPE /dmo/plane_type_id.
    
        METHODS display_attributes
          IMPORTING im_out TYPE REF TO if_oo_adt_classrun_out.
    
        CLASS-METHODS display_number_of_airplanes
          IMPORTING im_out TYPE REF TO if_oo_adt_classrun_out.
    
        CLASS-METHODS get_number_of_airplanes
          RETURNING VALUE(re_number_of_airplanes) TYPE i.
    
      PROTECTED SECTION.
    
        DATA name TYPE string.
        DATA planetype TYPE /dmo/plane_type_id.
    
      PRIVATE SECTION.
        CLASS-DATA number_of_airplanes TYPE i.
    
        METHODS get_technical_attributes
          IMPORTING im_planetype TYPE /dmo/plane_type_id
          EXPORTING ex_weight    TYPE i.
    ENDCLASS.
    
    
    
    CLASS lcl_airplane IMPLEMENTATION.
      METHOD constructor.
        me->name = im_name.
        me->planetype = im_planetype.
        lcl_airplane=>number_of_airplanes = lcl_airplane=>number_of_airplanes + 1.
      ENDMETHOD.
    
      METHOD display_attributes.
        me->get_technical_attributes(
            EXPORTING im_planetype = me->planetype
            IMPORTING ex_weight = DATA(l_weight)
        ).
        im_out->write( |{ me->name }: { me->planetype }, weight: { l_weight }| ).
      ENDMETHOD.
    
      METHOD display_number_of_airplanes.
        im_out->write( |Number of airplanes: { lcl_airplane=>number_of_airplanes }| ).
      ENDMETHOD.
    
      METHOD get_number_of_airplanes.
        re_number_of_airplanes = lcl_airplane=>number_of_airplanes.
      ENDMETHOD.
    
      METHOD get_technical_attributes.
        SELECT SINGLE weight
            FROM zoo_airplane
            WHERE type_id = @im_planetype
            INTO @ex_weight.
    
        IF sy-subrc <> 0.
          ex_weight = 100000.
        ENDIF.
      ENDMETHOD.
    
    ENDCLASS.
    
    CLASS lcl_passenger_plane DEFINITION INHERITING FROM lcl_airplane.
    
      PUBLIC SECTION.
        METHODS constructor
          IMPORTING
            im_name      TYPE string
            im_planetype TYPE /dmo/plane_type_id
            im_max_seats TYPE i.
    
        METHODS display_attributes REDEFINITION.
    
      PROTECTED SECTION.
    
      PRIVATE SECTION.
    
        DATA max_seats TYPE i.
    ENDCLASS.
    
    CLASS lcl_passenger_plane IMPLEMENTATION.
      METHOD constructor.
        super->constructor( im_name = im_name im_planetype = im_planetype ).
        me->max_seats = im_max_seats.
      ENDMETHOD.
    
      METHOD display_attributes.
    * We cannot call get_technical_attributes directly, because it is private
    *      me->get_technical_attributes(
    *            exporting im_planetype = me->planetype
    *            importing ex_weight = data(l_weight)
    *        ).
    *    im_out->write( |{ me->name }: { me->planetype }, weight: { l_weight }, max seats: { me->max_seats }| ).
    
        super->display_attributes( im_out = im_out ).
        im_out->write( |max seats: { me->max_seats }| ).
    
      ENDMETHOD.
    
    ENDCLASS.
    
    
    CLASS lcl_cargo_plane DEFINITION INHERITING FROM lcl_airplane.
    
      PUBLIC SECTION.
        METHODS constructor
          IMPORTING
            im_name      TYPE string
            im_planetype TYPE /dmo/plane_type_id
            im_max_cargo TYPE i.
    
        METHODS display_attributes REDEFINITION.
    
      PROTECTED SECTION.
    
      PRIVATE SECTION.
    
        DATA max_cargo TYPE i.
    ENDCLASS.
    
    CLASS lcl_cargo_plane IMPLEMENTATION.
      METHOD constructor.
        super->constructor( im_name = im_name im_planetype = im_planetype ).
        me->max_cargo = im_max_cargo.
      ENDMETHOD.
    
      METHOD display_attributes.
    * We cannot call get_technical_attributes directly, because it is private
    *      me->get_technical_attributes(
    *            exporting im_planetype = me->planetype
    *            importing ex_weight = data(l_weight)
    *        ).
    *    im_out->write( |{ me->name }: { me->planetype }, weight: { l_weight }, max cargo: { me->max_cargo }| ).
        super->display_attributes( im_out = im_out ).
        im_out->write( |max cargo: { me->max_cargo }| ).
      ENDMETHOD.
    
    ENDCLASS.
