Attribute methods calls are strongly ordered.
<img src="https://rawgit.com/BlackGad/PS.Build/master/.Assets/ExecutionOrder.svg"/>
<!--https://cdn.rawgit.com/BlackGad/PS.Build/master/.Assets/ExecutionOrder.svg-->

1. First called all assembly attributes 
```csharp
//Assembly
[assembly: AssemblyAttribute]
```
2. Next either field or event as field
```csharp
//Field
[FieldAttribute]
int _field;

//Event as field
[EventAttribute]
event EventHandler EventField;

//Enumeration fields
enum Enum
{
  [FieldAttribute]
  EnumValue
}
```
3. All method IO elements
```csharp
//Method IO
[return: ReturnAttribute]
int Method<[TemplateAttribute] TMethod>([ParameterAttribute] int parameter);

//Constructor IO
Constructor([ParameterAttribute] int parameter);

//Property IO
int Property
{
  [return: DefinitionLibrary.ReturnValue.All]
  get;
  set;
}

//Indexer IO
public int this[[ParameterAttribute] int index]
{
	[return: DefinitionLibrary.ReturnValue.All]
	get { throw new NotImplementedException(); }
	set { throw new NotImplementedException(); }
}
```
4. Method attributes (constructor and property setter/getter as well)
```csharp
//Constructor method
[ConstructorAttribute]
Constructor();

//Generic method
[MethodAttribute]
void Method();
```
5. Properties and custom event invocation definition
```csharp
//Indexer property
[PropertyAttribute]
public int this[int index] { get; set;}

//Property
[PropertyAttribute]
public int Property { get; set; }

//Custom event invocation property
[EventAttribute]
event EventHandler EventProperty { add {  } remove {  } }
```
6. Generic parameter attributes of type definitions
```csharp
//Class generic parameter attributes
class Class<[GenericParameterAttribute] T> {}

//Struct generic parameter attributes
struct Struct<[GenericParameterAttribute] T> {}

//Interface generic parameter attributes
interface IInterface<[GenericParameterAttribute] T> {}
```
7. Type definition targets
```csharp
//Class definition
[ClassAttribute]
class Class {}

//Struct definition
[StructAttribute]
struct Struct {}

//Interface definition
[InterfaceAttribute]
interface IInterface {}

//Enumeration definition
[EnumAttribute]
enum Enum {}

//Delegate definition
[DelegateAttribute]
delegate void Delegate();
```

8. Lattest attributes are **module**
```csharp
//Module
[module: ModuleAttribute]
```