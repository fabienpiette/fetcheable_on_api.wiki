# Predicates

## between

- controller:
```ruby
filter_by :bar, with: :between
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar][]=1&filter[bar][]=3'
```

- SQL:
```sql
"foo"."bar" BETWEEN 1 AND 3
```

## does_not_match

- controller:
```ruby
filter_by :bar, with: :does_not_match
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar]=toto'
```

- SQL:
```sql
"foo"."bar"  NOT ILIKE '%toto%'
```

## does_not_match_all

- controller:
```ruby
filter_by :bar, with: :does_not_match_all
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar][]=toto&filter[bar][]=tata]'
```

- SQL:
```sql
("foo"."bar" NOT ILIKE 'toto' AND "foo"."bar" NOT ILIKE 'tata')
```

## does_not_match_any

- controller:
```ruby
filter_by :bar, with: :does_not_match_any
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar][]=toto&filter[bar][]=tata]'
```

- SQL:
```sql
("foo"."bar" NOT ILIKE 'toto' OR "foo"."bar" NOT ILIKE 'tata')
```

## eq

- controller:
```ruby
filter_by :bar, with: :eq
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar]=toto'
```

- SQL:
```sql
"foo"."bar" = 'toto'
```

## eq_all

- controller:
```ruby
filter_by :bar, with: :eq_all
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar][]=toto&filter[bar][]=tata]'
```

- SQL:
```sql
("foo"."bar" = 'toto' AND "foo"."bar" = 'tata')
```

## eq_any

- controller:
```ruby
filter_by :bar, with: :eq_any
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar][]=toto&filter[bar][]=tata]'
```

- SQL:
```sql
("foo"."bar" = 'toto' OR "foo"."bar" = 'tata')
```

## gt

- controller:
```ruby
filter_by :bar, with: :gt
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar]=3'
```

- SQL:
```sql
"foo"."bar" > 3
```

## gt_all

- controller:
```ruby
filter_by :bar, with: :gt_all
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar][]=2&filter[bar][]=4'
```

- SQL:
```sql
("foo"."bar" > 2 AND "foo"."bar" > 4)
```

## gt_any

- controller:
```ruby
filter_by :bar, with: :gt_any
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar][]=2&filter[bar][]=4'
```

- SQL:
```sql
("foo"."bar" > 2 OR "foo"."bar" > 4)
```

## gteq

- controller:
```ruby
filter_by :bar, with: :gteq
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar]=5'
```

- SQL:
```sql
"foo"."bar" >= 5
```

## gteq_all

- controller:
```ruby
filter_by :bar, with: :gteq_all
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar][]=2&filter[bar][]=4'
```

- SQL:
```sql
("foo"."bar" >= 2 AND "foo"."bar" >= 4)
```

## gteq_any

- controller:
```ruby
filter_by :bar, with: :gteq_any
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar][]=2&filter[bar][]=4'
```

- SQL:
```sql
("foo"."bar" >= 2 OR "foo"."bar" >= 4)
```

## ilike

- controller:
```ruby
filter_by :bar, with: :ilike
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar]=toto'
```

- SQL:
```sql
"foo"."bar" ILIKE '%toto%'
```

## in

- controller:
```ruby
filter_by :bar, with: :in
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar][]=1&filter[bar][]=2'
```

- SQL:
```sql
"foo"."bar" IN (1, 2)
```

## in_all

- controller:
```ruby
filter_by :bar, with: :in_all
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar][]=1,2&filter[bar][]=3,4'
```


- SQL:
```sql
("foo"."bar" IN (1, 2) AND "foo"."bar" IN (3, 4))
```

## in_any

- controller:
```ruby
filter_by :bar, with: :in_any
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar][]=1,2&filter[bar][]=3,4'
```

- SQL:
```sql
("foo"."bar" IN (1, 2) OR "foo"."bar" IN (3, 4))
```

## lt

- controller:
```ruby
filter_by :bar, with: :lt
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar]=2'
```

- SQL:
```sql
"foo"."bar" < 2
```

## lt_all

- controller:
```ruby
filter_by :bar, with: :lt_all
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar][]=1&filter[bar][]=2'
```

- SQL:
```sql
("foo"."bar" < 1 AND "foo"."bar" < 2)
```

## lt_any

- controller:
```ruby
filter_by :bar, with: :lt_any
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar][]=1&filter[bar][]=2'
```

- SQL:
```sql
("foo"."bar" < 1 OR "foo"."bar" < 2)
```

## lteq

- controller:
```ruby
filter_by :bar, with: :lteq
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar]=2'
```

- SQL:
```sql
"foo"."bar" <= 2
```

## lteq_all

- controller:
```ruby
filter_by :bar, with: :lteq_all
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar][]=1&filter[bar][]=2'
```

- SQL:
```sql
("foo"."bar" <= 1 AND "foo"."bar" <= 2)
```

## lteq_any

- controller:
```ruby
filter_by :bar, with: :lteq_any
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar][]=1&filter[bar][]=2'
```

- SQL:
```sql
("foo"."bar" <= 1 OR "foo"."bar" <= 2)
```

## matches

- controller:
```ruby
filter_by :bar, with: :matches
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar]=toto'
```

- SQL:
```sql
"foo"."bar" ILIKE 'toto'
```

## matches_all

- controller:
```ruby
filter_by :bar, with: :matches_all
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar][]=toto&filter[bar][]=tata]'
```

- SQL:
```sql
("foo"."bar" ILIKE 'toto' AND "foo"."bar" ILIKE 'tata')
```

## matches_any

- controller:
```ruby
filter_by :bar, with: :matches_any
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar][]=toto&filter[bar][]=tata]'
```

- SQL:
```sql
("foo"."bar" ILIKE 'toto' OR "foo"."bar" ILIKE 'tata')
```

## not_between

- controller:
```ruby
filter_by :bar, with: :not_between
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar][]=1&filter[bar][]=3'
```

- SQL:
```sql
("foo"."bar" < 1 OR "foo"."bar" > 3)
```

## not_eq

- controller:
```ruby
filter_by :bar, with: :not_eq
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar]=2'
```

- SQL:
```sql
"foo"."bar" != 3
```

## not_eq_all

- controller:
```ruby
filter_by :bar, with: :not_eq_all
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar][]=1&filter[bar][]=3'
```

- SQL:
```sql
("foo"."bar" != 1 AND "foo"."bar" != 3)
```

## not_eq_any

- controller:
```ruby
filter_by :bar, with: :not_eq_any
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar][]=1&filter[bar][]=3'
```

- SQL:
```sql
("foo"."bar" != 1 OR "foo"."bar" != 3)
```

## not_in

- controller:
```ruby
filter_by :bar, with: :not_in
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar][]=1&filter[bar][]=3'
```

- SQL:
```sql
"foo"."bar" NOT IN (1, 3)
```

## not_in_all

- controller:
```ruby
filter_by :bar, with: :not_in_all
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar][]=1&filter[bar][]=3'
```

- SQL:
```sql
("foo"."bar" NOT IN (1) AND "foo"."bar" NOT IN (3))
```

## not_in_any

- controller:
```ruby
filter_by :bar, with: :not_in_any
```

- request:
```bash
curl -X GET 'http://localhost:3000/foo?filter[bar][]=1&filter[bar][]=3'
```

- SQL:
```sql
("foo"."bar" NOT IN (1) OR "foo"."bar" NOT IN (3))
```