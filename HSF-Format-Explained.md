The HSF format is a model format that is used in several Hudson Soft games including *Mario Party 4-8*, *Calling*, and *Hudson Selection Volume 4: Adventure Island* but not limited to the listed games. The format is organized as a header followed by an array of sections

## Header
The format starts with a 8-byte magic word that reads “HSFV037” terminated with a null byte. The section information then immediately follows with each section being described with a 4-byte offset and a 4-byte integer that is usually used for a count but is also used to describe the presence of certain sections. Sections should be skipped if they have a count of 0.


```c
typedef struct hsf_header
{
	char magic[8]; //Always HSFV037
	HSFSectionInfo fog_data; //Controls Fog Settings
	HSFSectionInfo color_data;
	HSFSectionInfo material_data;
	HSFSectionInfo attribute_data;
	HSFSectionInfo vertex_data;
	HSFSectionInfo normal_data;
	HSFSectionInfo texcoord_data;
	HSFSectionInfo face_data; //Makes Shapes out of Vertices
	HSFSectionInfo object_data; //Acts like Bones in a Traditional 3D Model
	HSFSectionInfo texture_data; //Gives Textures to Map onto Model
	HSFSectionInfo palette_data; //Gives Palettes for the Texture to Use
	HSFSectionInfo motion_data; //Used for Animating Models
	HSFSectionInfo cenv_data; //Unused
	HSFSectionInfo skeleton_data; //Unused
	HSFSectionInfo part_data; //Unused
	HSFSectionInfo cluster_data; //Unused
	HSFSectionInfo shape_data; //Unused
	HSFSectionInfo map_attribute_data; //Unused
	HSFSectionInfo matrix_data; //Used for Unknown Purpose
	HSFSectionInfo order_data; //List of Indices Used for Various Purposes
	HSFSectionInfo string_data;
} HSFHeader;
```
```c
typedef struct hsf_section
{
	int data_offset;
	int count;
} HSFSectionInfo;
```

## Color Data
The color data is stored as an array of headers describing the color data itself followed by a longer array of colors with 8 bits used for each color channel with 4 color channels describing red, green, blue, and alpha. The number of color headers is described in the section info for the color data. The color data offsets are relative to after the end of all of the headers. The name at the start of the header can be used as a sort of identifier for the specific header instance.

```c
typedef struct color_data_header
{
	int color_data_name_offset; //Relative to Start of String Table
	int unknown;
	int color_data_offset; //Relative to Start of Color Data after Color Data Headers
} ColorDataHeader;
```

## Material Data
The material data is stored as an array of structs containing data describing each material that can be used by a face. The name at the start of the struct can be used as a sort of identifier for the specific struct instance. The number of materials is described in the section info for the material data. The material flags are ORed with  the render flags in the associated object to calculate the true material flags to use. The last 4 bits of the alternate flags calculate which pass a material uses. If a material uses any pass but the first, Z-Buffer writes are disabled. The vertex mode calculates which special per-vertex features a material uses such as a NBT table or using colors. The colors in the material data are stored as 3 channels of 8 bits describing the red, green, and blue channels of the color. The lit ambient color is affected by lighting while the ambient color isn't affected by lighting. The shadow color describes the color shadows will be when casted. The transparency float is inverted and is from 0-1 with 0 being fully opaque and 1 being fully transparent. The true material flags can describe whether to cull backfaces, the blend mode to use, whether to highlight the model, and whether to skip writing partially transparent pixels among other things. The texture count describes the number of textures to use with 0 being equivalent to being untextured. The first attribute describes the starting index into the ordering table that the game uses to find an attribute number. 

```c
typedef struct material_data
{
	int material_name_offset; //Relative to Start of String Table
	int unknown;
	short alt_flags; //Alternate flags
	u8 vtx_mode; //Vertex Mode
	char lit_ambient_color[3];
	char ambient_color[3];
	char shadow_color[3];
	float unk_float[2];
	float transparency; //Inverted
	float unknowns[2];
	float reflect_brightness;
	float unk;
	int material_flags;
	int texture_count;
	int first_attribute;
} MaterialData;
```
```c
#define PASS_BITS 0xF
#define VTXMODE_DEFAULT 0x1
#define VTXMODE_USE_NBT 0x2
#define VTXMODE_USE_COLOR 0x4
#define DONT_CULL_BACKFACES 0x2
#define BLEND_MODE_MASK 0x30
#define BLEND_MODE_SRCALPHA_ONE 0x10
#define BLEND_MODE_ZERO_INVSRCCLR 0x20
#define BLEND_MODE_SRCALPHA_INVSRCALPHA 0x0
#define PUNCHTHROUGH_ALPHA_BITS 0x1200
#define HIGHLIGHT_ENABLE 0x100
```

## Attribute Data
The attribute data describes the attributes for textures. The name at the start of the struct can be used as a sort of identifier for the specific struct instance. The NBT and texture enable flags act like bools with 1.0 enabled and 0.0 disabled. The base texture scale and position describe the default settings of the texture animation as 2-component vectors. The wrap modes are set to 1 enabling the wrap in that axis and 0 disabling the wrap in that axis. The texture flags control flags such as whether to use filters and mipmaps. The last integer describes which header to use in the array of texture headers. 

```c
typedef struct attribute_data
{
	int attribute_name_offset; //Relative to Start of String Table
	int tex_anim_offset; //Replaced with Pointer to Texture Animation at Runtime
	char unk[12];
	float nbt_enable; //1.0 for enabled, 0.0 for disabled
	float texture_enable; //1.0 for enabled, 0.0 for disabled
	float dontedit;
	Vector2 base_texture_scale;
	Vector2 base_texture_pos;
	char unknowns[52];
	int wrap_mode_s;
	int wrap_mode_t;
	char unknown[12];
	int mipmap_max_lod;
	int texture_flags;
	int texture_index;
} AttributeData;
```
```c
#define WRAP_CLAMP 0
#define WRAP_REPEAT 1
#define ENABLE_NEAREST_FILTER 0x40
#define ENABLE_MIPMAP 0x80
```

## Vertex Data
The vertex data is stored as an array of headers describing the vertex data itself followed by a longer array of vertices with 3 floats used for each vertex with the 3 floats representing the X, Y, and Z coordinates respectively in that order. The number of vertex headers is described in the section info for the vertex data. The vertex data offsets are relative to after the end of all of the headers. The name at the start of the header can be used as a sort of identifier for the specific header instance. 

```c
typedef struct vertex_data_header
{
	int vertex_data_name_offset; //Relative to Start of String Table
	int unknown;
	int vertex_data_offset; //Relative to Start of Vertex Data after Vertex Data Headers
} VertexDataHeader;
```

## Normal Data
The normal data is stored as an array of headers describing the normal data itself followed by a longer array of normals with the format of each normal decided by the count in the cenv data. A normal type of 0 means the normal components are signed 8 bit integers while a normal type of 1 means the normals are floating point numbers. All normals are 3-component vectors. The number of normal headers is described in the section info for the normal data. The normal data offsets are relative to after the end of all of the headers. The name at the start of the header can be used as a sort of identifier for the specific header instance.

```c
typedef struct normal_data_header
{
	int normal_data_name_offset; //Relative to Start of String Table
	int unknown;
	int normal_data_offset; //Relative to Start of Normal Data after Normal Data Headers
} NormalDataHeader;
```
```c
#define NORMAL_S8 0
#define NORMAL_FLOAT 1
```
## Texture Coordinate Data
The texture coordinate data is stored as an array of headers describing the texture coordinate data itself followed by a longer array of texture coordinates as 2 component vectors. The number of texture coordinate headers is described in the section info for the texture coordinate data. The texture coordinate data offsets are relative to after the end of all of the headers. The name at the start of the header can be used as a sort of identifier for the specific header instance. The format of the texture coordinate data header is shown below.

```c
typedef struct texcoord_data_header
{
	int texcoord_data_name_offset; //Relative to Start of String Table
	int unknown;
	int texcoord_data_offset; //Relative to Start of Texture Coordinate Data after Texture Coordinate Data Headers
} TexcoordDataHeader;
```

## Face and Triangle Strip Data
The face data describes how vertices connect to form shapes. The face data is stored as an array of face headers followed by an array of faces and then by an array of triangle strips. The face data offsets in the face data headers are relative to the end of the face data headers. The face data is stored as a union of structs with the union member being decided based on whether the shape is a triangle or quad. The polygon type decides whether to interpret the shape as a triangle, quad, or triangle strip. The lower 12 bits of the material index is used to lookup which struct in the material array to use to decide various rendering parameters. The indices are used to look up data for the individual vertices on the face with triangles having 3 vertices and quads having 4 vertices. The indices are ordered vertex index, normal index, color index, and texture coordinate index. The next surface_count faces must be read to render the polygon properly. The last vertex of the quad is reused for the vertex count and data offset of the triangle strip for that face. The base offset for triangle strips is based on the end of the last face data array. The triangle strips are stored as an array of 4 indices stored in the same order as the face data indices. The next triangle_strip_vertex_count faces must be read to render triangle strips properly. The last 12 bytes of the face are NBT data that is shared across the whole face.

```c
typedef struct face_data_header
{
	int face_name; //Relative to Start of String Table
	int surface_count;
	int face_data_offset; //Relative to Start of Face Arrays after Face Data Headers
} FaceDataHeader;
```
```c
typedef union face_data
{
	struct {
		u16 poly_type; //Polygon Type
		u16 material_index; //Only Lower 12 Bits are Used
		u16 indices[4][3];
		int triangle_strip_vertex_count;
		int triangle_strip_data_offset;
		float nbt_data[3];
	} tri_face;
	struct {
		u16 poly_type; //Polygon Type
		u16 material_index; //Only Lower 12 Bits are Used
		u16 indices[4][4];
		float nbt_data[3];
	} quad_face;
} FaceData;
```
```c
typedef struct tristrip_data
{
	u16 index[4];
} TristripData;
```
```c
#define POLYGON_TRIANGLE 2
#define POLYGON_QUAD 3
#define POLYGON_TRIANGLE_STRIP 4
#define VERTEX_INDEX 0
#define NORMAL_INDEX 1
#define COLOR_INDEX 2
#define TEXCOORD_INDEX 3
#define MATERIAL_INDEX_MASK 0xFFF
```

## Object Data
The object data is basically the glue that connects various parts of the model together. The objects can be closely compared to bones in a model with the order of objects being determined through a parent-child system. The object name is used to look up objects by name for purposes such as connecting them to bones. The root object is the first object with -1 in its global index. The children are looked up through the order table to translate them to a real object index with a loop through all of an objects children starting with the first child being used as the index into the order table. Meshes are the renderable entities of a model and can have their own children. The base translation, scale, and rotation as 3-component vectors are the translation, scale, and rotation before they are affected by animation. The current translation, scale, and rotation vectors are used to generate matrices for model transformation on the fly. The rotation vectors are in degrees and aren't rotated among specific axes if they are 0 degrees. The cull check box vertices are used for frustum culling to reduce the number of drawn objects to improve performance. The indices towards the end of the object data relate the object to various other model data used for rendering. The hook offset is filled in at runtime when a model wants to be attached to another model.

```c
typedef struct object_data
{
	int object_name_offset; //Relative to Start of String Table
	int object_type; //Used to determine whether Object is a Mesh
	int constant_data_offset; //Null in File
	int render_flags; //Combined with material flags to get true material flags
	int global_index; //Value of -1 Means Index is the Root Object
	int children_count; 
	int first_child;
	Vector3 base_trans;
	Vector3 base_scale;
	Vector3 base_rot; //Degrees
	Vector3 curr_trans;
	Vector3 curr_scale;
	Vector3 curr_rot; //Degrees
	Vector3 cull_check_box_min;
	Vector3 cull_check_box_max;
	char unknowns[136];
	int face_index;
	int vertex_data_index;
	int normal_data_index;
	int color_data_index;
	int texcoord_data_index;
	int material_data_offset; //Null in File
	int attribute_index;
	int unknown_int[5];
	int hook_offset; //Always 0 in File
	int cenv_index; //Used for Unknown purpose
	int file_offset[2];
} ObjectData;
```

```c
#define OBJECT_TYPE_PARENT 0
#define OBJECT_TYPE_MESH 2
#define HIGHLIGHT_FRAME_MASK 0xF0

```

## Texture Data
The data to use for loading textures is stored here. The data is organized as a series of texture headers followed by the raw texture data. The max LOD setting in the header can override the LOD setting in the attribute data, but the setting needs to be subtracted by 1 before being used. The format byte in the header specifies the texture format to use which each equate to one texture format used by the GX. Paletted formats are an exception with them being able to equate to two formats depending on the bpp setting. The IA8 palette format can optionally use the palette_length field as an indirect offset to another palette based off the original palette's offset when the lowest 4 bits are masked out and that is doubled. A bpp setting of 8 or greater means the image is of CI8 format rather than CI4 format. The palette length can also be thought of the number of colors used. The palette index is used to look up a palette from the array of palette headers. The texture offset is a 32-byte aligned offset to the raw texture data with a base immediately after the texture headers.

```c
typedef struct texture_data_header
{
	int texture_name_offset; //Relative to Start of String Table
	int max_lod; //Subtract 1 before using
	u8 format; //Color format of Each Pixel
	u8 bpp; //Used for Selecting CI4/CI8
	u16 width;
	u16 height;
	u16 palette_length;
	char texture_tint[4]; //Used only for Grayscale Textures
	int palette_index;
	int pad;
	int texture_offset; //Relative to Start of Texture Data after Headers
} TextureDataHeader;
```

```c
#define TEXTURE_FORMAT_I4 0
#define TEXTURE_FORMAT_I8 1
#define TEXTURE_FORMAT_IA4 2
#define TEXTURE_FORMAT_IA8 3
#define TEXTURE_FORMAT_RGB565 4
#define TEXTURE_FORMAT_RGB5A3 5
#define TEXTURE_FORMAT_RGBA8 6
#define TEXTURE_FORMAT_CMPR 7
#define TEXTURE_FORMAT_RGB565_PALETTE 9
#define TEXTURE_FORMAT_RGB5A3_PALETTE 10
#define TEXTURE_FORMAT_IA8_PALETTE 11
```

## Palette Data
The palette data is basically references each of the palettes one by one. The palette lengths are only a convenience for reading off the palette data and aren't actually used by the game. The palette offsets are 32-byte aligned offsets relative to the last palette header.

```c
typedef struct palette_data_header
{
	int palette_name; //Relative to Start of String Table
	int unknown;
	int palette_length; //Ignored
	int palette_offset; //Relative to Start of Palette Data after Headers
} PaletteDataHeader;
```

## Motion Data
This data is completely unknown.

## Order Table
The order table is a list of integers describing the indices of various things within the file. The order table is indexed mainly for objects and attributes.

## String Table
The string table is a list of null-terminated strings used for giving names to various parts of the model. The strings are referenced throughout the model through offsets within the string table.