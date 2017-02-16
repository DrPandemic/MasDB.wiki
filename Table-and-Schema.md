# Table
A table follow a schema. The table saves its data on multiple [[Store]].

## Hypothesis
We could try to encourage a table to save its data on the same store but not enforcing it. I think this could speed up reads.

# Schema
A schema dictate what data can be saved on a table's row. It also contains some metadata like the requested replication factor. Each column has a name and a type.

All the inserted data should be tested against the schema before insertion.

## Types
Initially, MasDB will only offer simple Elixir's types.
- [elixir's binary](https://hexdocs.pm/elixir/Kernel.html#is_binary/1)
- [elixir's bitstring](https://hexdocs.pm/elixir/Kernel.html#is_bitstring/1)
- [elixir's string](https://hexdocs.pm/elixir/String.html#valid?/1)
- boolean
- float
- int
- number