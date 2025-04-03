# Solution after implementing part 1

## Global Class

    CLASS z_abapoo_main_08_part1 DEFINITION
      PUBLIC
      FINAL
      CREATE PUBLIC .
    
      PUBLIC SECTION.
        INTERFACES if_oo_adt_classrun.
      PROTECTED SECTION.
      PRIVATE SECTION.
    ENDCLASS.
    
    
    
    CLASS Z_ABAPOO_MAIN_08_PART1 IMPLEMENTATION.
    
    
      METHOD if_oo_adt_classrun~main.
        DATA l_basic_airplane TYPE REF TO lcl_airplane.
        DATA l_cargo_plane TYPE REF TO lcl_cargo_plane.
        DATA l_passenger_plane TYPE REF TO lcl_passenger_plane.
    
        DATA airplanes TYPE TABLE OF REF TO lcl_airplane.
    
        lcl_airplane=>display_number_of_airplanes( out ).
    
        l_basic_airplane = NEW #( im_name = 'Basic Plane' im_planetype = 'Boeing' ).
        APPEND l_basic_airplane TO airplanes.
    
        l_cargo_plane = NEW #( im_name = 'Cargo Plane' im_planetype = 'Boeing' im_max_cargo = 1000 ).
        APPEND l_cargo_plane TO airplanes.
    
        l_passenger_plane = NEW #( im_name = 'Passenger Plane' im_planetype = 'Airbus'  im_max_seats = 500 ).
        APPEND l_passenger_plane TO airplanes.
    
        lcl_airplane=>display_number_of_airplanes( out ).
    
        LOOP AT airplanes INTO DATA(l_airplane).
            l_airplane->display_attributes( out ).
        ENDLOOP.
    
      ENDMETHOD.
    ENDCLASS.

## Local Types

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

# Full solution

## Global Class

    CLASS z_abapoo_main_08 DEFINITION
      PUBLIC
      FINAL
      CREATE PUBLIC .
    
      PUBLIC SECTION.
        INTERFACES if_oo_adt_classrun.
      PROTECTED SECTION.
      PRIVATE SECTION.
    ENDCLASS.
    
    
    
    CLASS Z_ABAPOO_MAIN_08 IMPLEMENTATION.
    
    
      METHOD if_oo_adt_classrun~main.
        DATA l_carrier TYPE REF TO lcl_carrier.
        DATA l_basic_airplane TYPE REF TO lcl_airplane.
        DATA l_cargo_plane TYPE REF TO lcl_cargo_plane.
        DATA l_passenger_plane TYPE REF TO lcl_passenger_plane.
    
        l_carrier = NEW #( 'WEFEL - We fly everything lines' ).
    
        l_basic_airplane = NEW #( im_name = 'Basic Plane' im_planetype = 'Boeing' ).
        l_carrier->add_airplane( l_basic_airplane ).
    
        l_cargo_plane = NEW #( im_name = 'Cargo Plane' im_planetype = 'Boeing' im_max_cargo = 1000 ).
        l_carrier->add_airplane( l_cargo_plane ).
    
        l_passenger_plane = NEW #( im_name = 'Passenger Plane' im_planetype = 'Airbus'  im_max_seats = 500 ).
        l_carrier->add_airplane( l_passenger_plane ).
    
        l_carrier->display_attributes( out ).
    
      ENDMETHOD.
    ENDCLASS.

## Local Types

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
    
    
    
    CLASS lcl_carrier DEFINITION.
    
      PUBLIC SECTION.
        METHODS constructor
          IMPORTING
            im_name TYPE string.
    
        METHODS add_airplane
          IMPORTING
            im_airplane TYPE REF TO lcl_airplane.
    
        METHODS display_airplanes
          IMPORTING
            im_out TYPE REF TO if_oo_adt_classrun_out.
    
        METHODS display_attributes
          IMPORTING
            im_out TYPE REF TO if_oo_adt_classrun_out.
    
      PROTECTED SECTION.
    
      PRIVATE SECTION.
        DATA name TYPE string.
        DATA airplanes TYPE TABLE OF REF TO lcl_airplane.
    ENDCLASS.
    
    CLASS lcl_carrier IMPLEMENTATION.
      METHOD constructor.
        me->name = im_name.
      ENDMETHOD.
    
      METHOD add_airplane.
        APPEND im_airplane TO me->airplanes.
      ENDMETHOD.
    
      METHOD display_airplanes.
        LOOP AT me->airplanes INTO DATA(l_airplane).
          l_airplane->display_attributes( im_out ).
        ENDLOOP.
      ENDMETHOD.
    
      METHOD display_attributes.
        im_out->write( me->name ).
        me->display_airplanes( im_out ).
      ENDMETHOD.
    
    ENDCLASS.
