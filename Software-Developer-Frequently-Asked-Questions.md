# What is the SBCA Unified Data Standard Framework?

SBCA Unified Data Standard Framework is a codebase for generating, reading, and writing the `.uds` file type. It is also where all change proposals are maintained.

# How do I make use of that code in my application?

Any software that targets the .Net Framework can easily and directly import the compiled code by installing [this nuget package.](https://www.nuget.org/packages/SBCA.UnifiedDataStandard.Framework)
Any software that does not target the .Net Framework can still use the code in this repository as reference for implementations targeting additional platforms.

# If I think the UDS should be changed or added to, what is the process for making those suggestions?

To propose changes to the UDS, make a Pull Request with your suggested changes on the UDS github repo. Your proposal will be reviewed by SBCA and considered for inclusion in the next version.

# How can I know if a particular file adheres to the UDS?

To ensure a file adheres to the UDS we use something called Schema Validation. This allows files to be automatedly compared to a Schema standard to see if any part of the file does not match. For a brief explanation of the basics of this technology, check out the tutorial found [here](https://json-schema.org/understanding-json-schema/about.html#about).

# I have additional proprietary information that I want to include in the UDS file, can I do this and the file still be a valid UDS file?

Yes you can make any additions you want to the UDS file. As long as the requirements of the fields expected by the UDS schema remain valid, the file will be a valid UDS file.

# The UDS requires a valid enumeration option for Lumber Species and Grade, how do I specify in the UDS a proprietary material that is not currently supported by the UDS enumerations?

By specifying a new lumber material with the “Other” enumeration for the Lumber `Species`, `Grade`, `GradingMethod `properties, setting the `Structure` property to `LaminatedVeneerLumber` and filling in the Description field. For example, an implementation of [Rigidlam 2.0E LVL](https://www.roseburg.com/Product/rigidlam-lvl/) the lumber material section of the .component file might look something like this:

```
"lumbers": [
    {
      "guid": "7c63f506-816b-41e7-b5b0-b91d99c50a6d",
      "description": "Rigidlam 2.0E LVL",
      "materialType": "Lumber",
      "nominalThickness": "3.5",
      "nominalWidth": "3.5",
      "actualThickness": 3.5,
      "actualWidth": 3.5,
      "grade": "Other",
      "species": "Other",
      "treatmentType": "Untreated",
      "gradingMethod": "Other",
      "structure": "LaminatedVeneerLumber"
    }
  ],
```


