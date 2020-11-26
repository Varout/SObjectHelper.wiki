## Copyright

Copyright (c) 2020, Jason Auger
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## References

- [Salesforce ENUM Information](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_enum_Schema_DisplayType.htm)
- [Salesforce Picklist Entry Information](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_class_Schema_PicklistEntry.htm#apex_class_Schema_PicklistEntry)

### Schema.Picklist (Picklist Entry Methods)

SObject detail taken from the Salesforce documentation page.
The following are methods for PicklistEntry. All are instance methods.

- getLabel(): `String`

Returns the display name of this item in the picklist.


- getValue(): `String`

Returns the value of this item in the picklist.


- isActive(): `Boolean`

Returns true if this item must be displayed in the drop-down list for the picklist field in the user interface, false otherwise.


- isDefaultValue(): `Boolean`

Returns true if this item is the default value for the picklist, false otherwise. Only one item in a picklist can be designated as the default.