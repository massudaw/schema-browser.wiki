Welcome to the schema-browser wiki!

# Types
   * Primitive : int, double
   * Array : prim{}
   * Interval : prim()
   * Optional : type*
   

# Relations
  Notation - ([ref],[(rel_origin,operator,rel_target)],[target_pk])
  

## Reflexive
   Reference with value equality, the referenced value is the table pk

   Example  (int , = , int)
## NonInjective Intersection
   the target pk of one of the keys only contains the referenced key

   Example  (int , = , int{}) (int, = , int()) (int(), @> , int()) (int{}, @> , int{})

## ArrayReference
   The reference value is an array and the target has the same primitive type and the relation is reflexive    
   
   Example (int{},=, int)

## Constrained Array Reference
   One of the product reference has different cardinality 
   
   Example [(int,=,int),(int{},=,int{})]

## Partial relation
   When the reference is just a subset of the origin relation. The result has  higher cardinality and always 
    
   Example ([int],[(int,=int)],[int,int])

# Constraints

## PKConstraint 
Enforce uniqueness over the key product and also non nulability

## UniqueConstraint
Enforce uniqueness over the key product

## Referenced Constraint
When the reference field constains a constraint that contains the origin pk the target subset is also constrained