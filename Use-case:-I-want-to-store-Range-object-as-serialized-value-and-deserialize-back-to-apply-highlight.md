### Prerequisites
* valid HTML document
* immutable HTML document between serialization and deserialization of Range

###
```javascript
const rangee = new Rangee({ document });
const rangeRepresentationStorage = [];
const selection = document.getSelection();

if (selection && selection.rangeCount > 0) {
    const range = selection.getRangeAt(0);
    if (range) {
        const rangeRepresentation = rangee.serializeAtomic(range);
        console.log(rangeRepresentation);
        rangeRepresentationStorage.push(rangeRepresentation);
        selection.removeAllRanges();
    }
    // reload html document
    rangeRepresentationStorage.forEach(rangeRepresentation => {
        const ranges = rangee.deserilaizeAtomic(rangeRepresentation);
        ranges.forEach(range => {
            const highlight = document.createElement("mark")
            range.surroundContents(highlight);
        })
    }) 
}
```