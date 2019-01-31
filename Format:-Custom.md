Although `abaK` already has several built-in formats, sometimes you may need to deal with constant data in a different format, like an existing legacy table. In order to accomplish that, you can implement new custom `FORMAT` classes.

# Steps to implement a custom format class
1. Create a new class inheriting from `ZCL_ABAK_FORMAT_CUSTOM` and implement method `CONVERT()` making sure it populates:
   - `ET_K` with the constants data.
   - `E_NAME` with the description of the format

   You can use auxiliary protected method `ADD_KV()` to add lines to `ET_K`;

2. Use `ZCL_ABAK_FACTORY=>GET_CUSTOM_INSTANCE()` to get an `abaK` instance with your new custom format.

## 1. Build the custom format class
Imagine the constants you need already exist in an old table called `ZXYZ_COMPANIES`. This table is a simple list of companies (`MANDT`+`BUKRS`) but we want to use `abaK` to access it instead of selecting it directly (to decouple from the legacy code (using an [Adapter pattern](https://en.wikipedia.org/wiki/Adapter_pattern)). Thus we'll need to build a custom format.

Create class `ZCL_XYZ_COMPANIES_ABAK_FORMAT` inheriting from `ZCL_ABA_FORMAT_CUSTOM` and implement method `CONVERT()`:
```
class ZCL_XYZ_COMPANIES_ABAK_FORMAT definition
  public
  inheriting from ZCL_ABAK_FORMAT_CUSTOM
  final
  create public .

public section.
  methods ZIF_ABAK_FORMAT~CONVERT redefinition .
protected section.
private section.
ENDCLASS.

CLASS ZCL_XYZ_COMPANIES_ABAK_FORMAT IMPLEMENTATION.

METHOD zif_abak_format~convert.
  DATA: t_bukrs TYPE STANDARD TABLE OF bukrs.
  FIELD-SYMBOLS: <bukrs> LIKE LINE OF t_bukrs.

  CLEAR: et_k, e_name.

  IF et_k IS SUPPLIED.
    SELECT bukrs FROM zxyz_companies INTO TABLE t_bukrs.

    LOOP AT t_bukrs ASSIGNING <bukrs>.
      add_kv( EXPORTING i_fieldname = 'BUKRS'
                        i_low       =  <bukrs>
              CHANGING  ct_k        = et_k ).
    ENDLOOP.
  ENDIF.

  IF e_name IS SUPPLIED.
    e_name = 'Legacy table ZXYZ_COMPANIES'.
  ENDIF.

ENDMETHOD.
ENDCLASS.
```
Notice how simple the code is. Just create a class that inherits from `ZCL_ABAK_FORMAT_CUSTOM` and implement the `CONVERT()` method, returning both `ET_K` and `E_NAME`, if requested. Note also as the auxiliary protected method `ADD_KV()` is used to simplify populating `ET_K`.

## 2. Use it
Get a reference to a `ZIF_ABAK` instance using the factory's method specific for custom objects `GET_CUSTOM_INSTANCE()`. Check [[ Instantiating abaK ]] to learn more about this:
```
DATA: o_abak TYPE zif_abak,
      o_xyz_companies_format TYPE REF TO zcl_xyz_companies_abak_format,

CREATE OBJECT o_xyz_companies_format.
o_abak = zcl_abak_factory=>get_custom_instance( io_format = o_xyz_companies_format ).

IF i_bukrs IN o_abak->get_range( i_fieldname = 'BUKRS' ).
  WRITE 'This company is in table ZXYZ_COMPANIES'.
ENDIF.
```
Note that here the `GET_CUSTOM_INSTANCE()` can be called without an `IO_CONTENT` because our custom format doesn't need one.

# Why not contribute with your own generic formats?
If you believe your format is generic and can be used by others, please consider contributing by proposing that your custom format is added to the abaK repository.
