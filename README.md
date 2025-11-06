# Mapping-Tool

## About

This tool utilizes the Geocoding API from the US Census Bureau to take an address and return geographic information about its location such as state, county, county subdivision, and incorporated area where these are available. These results are then used to determine whether or not a particular address is inside the eligible boundaries for a specified municipal aggregation program.

The intended starting conditions for this tool are generated from the list management tool but can also be created manually. Simply populate columns B, C, D, and E with the appropriate data (address, city, state, ZIP). Addresses should be reasonably close to a valid mailing address and free of "junk". This means it should be closer to `168 Market St E` instead of something like `168 Market St E Old Post Office 3rd Floor`. If there is an apartment or unit number included in the address, it will be automatically trimmed for efficiency.
> [!NOTE]
> If you are populating data manually, add an id (normally the account number) to column A. This is required for the tool to know when to stop processing. Columns F (EDC) and M (Mapped Aggregation) will normally be automatically populated by the list management tool, but if the user is manually entering data, these fields can be skipped.

## Usage

In the Excel ribbon, there is a Geocoding tab containing the controls for this tool.
### 1. Save Mapping
  This is only used in the case where the user manually enters their data. This will open a file dialog window prompting the user to save the file somewhere else. The funcitonality does not change if this button is not utilized, but it will save the results in the parent file, requiring the user to copy to the desired folder after geocoding is complete.
### 2. Run Geocoding
This button starts the Geocoding process. It is divided into three steps:

**Preprocessing**\
   Takes the data entered in column B and formats it for geocoding by removing any apartment or unit numbers, trimming any junk data, and setting the address to uppercase. This trimmed address is placed into column F. This ensures the Census API has the best chance of returning matching address data.

**Processing**\
   Feeds the data into the Census API by creating a custom URL that returns the fields we consider most important and parses the result. This result will be populated into several hidden columns.\
   `Matched Address` - The matched address from the API. Usually this matches the input, but it may be more consistently formatted in the case of stylistic differences. For example, `168 Market St E` vs `168 E Market St`.\
   `Census Inc Place ` - The incorporated place the input address is geocoded into. This should always be a city or village, but may sometimes be a CDP (Census Designated Place), which we treat as unincorporated for our purposes.\
   `Census CouSub` - The county subdivision the input address is geocoded into. This will always be a township in OH, but in IL there are both townships and precincts, which we treat as equivalent.\
   `Census County` - The county the input address is geocoded into.\
   `Census Mapped` - The most specific geocoding result according to the previous two columns. Sometimes an address will be geocoded into both a county subdivision and an incorporated place. In this case, we return the incorporated place because it is more specific. Otherwise, if one is empty, this will be the same as the non-empty field.\
   
**Postprocessing**\
   Creates a final geocoding result with the reuslts from columns I, J, and K. If there is a value in column I (Census Inc Place), this will be the result unless that is a CDP. Otherwise, the result will be a combination of J (Census CouSub) and K (Census County). For example, if those fields read as `-` `Richfield township` `Summit County`, the resulting location will be `Richfield township, Summit`
   If all 3 fields are empty (we use a dash `-` to indicate an empty value), then that address is classified as `No Result`. This means the Census API could not return a match for the provided address. In this case, column N (Dispositioned Commnuity) is left empty (populated with `-`) and column O (Maps In (Y/N)) is populated with `No Result (Y)`
> [!NOTE]
> If we cannot determine a geographic location, any address without a result has cannot be deemed as ineligible, so we use the default Y to mark eligibility.
If this is being used to determine eligibility for a community mailing, the user is required to populate column O (Maps In (Y/N)) with either `Y` or `N` using the value in column N (Dispositioned Community) to determine whether the address is eligible `Y`, or not `N`

### 3. Reset
  If for any reason the data needs wiped and returned to the base state, this clears all data below the header row.

### 4. Validate Results
  Creates a pivot table on a new sheet showing the counts and details for the data after geocoding is complete. This will show the data based on the value in column O (Maps In(Y/N))
