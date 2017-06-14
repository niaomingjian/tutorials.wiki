# Serialization
1. @JsonAnyGetter - using a Map field as standard properties  
2. @JsonGetter -  mark the specified method as a getter method  
3. @JsonPropertyOrder - specify the order of properties on serialization  
4. @JsonRawValue - instruct the Jackson to serialize a property exactly as is  
5. @JsonValue - indicates a single method that should be used to serialize the entire instance  
6. @JsonRootName - if wrapping is enabled – to specify the name of the root wrapper to be used  
7. @JsonSerialize - indicate a custom serializer will be used to marshall the entity  

# Deserialization
1. @JsonCreator - tune the constructor/factory used in deserialization  
2. @JacksonInject - indicate a property that will get its value from the injection and not from the JSON data  
3. @JsonAnySetter - properties from JSON will simply be added to the map  
4. @JsonSetter - used to mark the method as a setter method  
5. @JsonDeserialize - indicate the use of a custom deserializer  

# Property Inclusion
1. @JsonIgnoreProperties - mark a property or a list of properties to be ignored at the **class level**  
2. @JsonIgnore - mark a property to be ignored at the **field level**  
3. @JsonIgnoreType - mark all properties of annotated type to be ignored  
4. @JsonInclude - exclude properties with empty/null/default values  
5. @JsonAutoDetect - override the default semantics of which properties are visible and which are not  

# Polymorphic Type Handling???

# General Annotations
1. @JsonProperty - indicate the property name in JSON  
2. @JsonFormat - specify a format when serializing Date/Time values  
3. @JsonUnwrapped - define that a value should be **unwrapped/flattened** when serialized  
4. @JsonView - indicate the View in which the property will be included for serialization/deserialization  
5. @JsonManagedReference, @JsonBackReference - handle parent/child relationships and work around loops  
6. @JsonIdentityInfo - indicate that Object Identity is to be used when serializing/deserializing values(to deal with infinite recursion type of problems)  
7. @JsonFilter - specifies a filter to be used during serialization  

# Custom Annotation
make use of the @JacksonAnnotationsInside annotation to create "combo-annotations".

# MixIn Annotations

# Disable Jackson Annotation
MapperFeature.USE_ANNOTATIONS

