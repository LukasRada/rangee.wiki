## rangee methods
### Serialization
#### `rangee.serialize(range: Range): string`
Returns serialized, compressed and encoded representation of Range object.
#### `rangee.serializeAtomic(range: Range): string`
Returns serialized, compressed and encoded representation of artificially created Range objects. The artifical Range object represents an atomic value of range which could be serialized and deserialized back only as a text node of HTML.