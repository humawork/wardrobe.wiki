# Alias setters

## Usage

```ruby
class Person
  include Atrs
  plugin :alias_setters

  attribute :first_name, String, alias_setter: :given_name
  attribute :last_name, String, alias_setter: :surname
end

person = Person.new(given_name: 'Example', surname: 'Person')
person.first_name #=> 'Example'
person.last_name #=> 'Person'
```
