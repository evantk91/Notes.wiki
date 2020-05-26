

* As a first step, we set up the encoding examples:
```
describe("Encoding examples", () => {
    it("returns the correct decimal value for 'A'", () => {
        const input = "A";
        const output = 16777217;

        const encoded = encode(input);

        assert.ok(encoded === output);
    })
})
```