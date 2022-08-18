## How do things start?

A group of researchers with a shared research goal, data to address the research. Don't want to centrally deposit or email around an analysis plan. No TRE. This is not the only use case but the most common.

They will need to agree to:

1. Get ethical and governance approval to use their data for the research
2. Set up a server to run the software needed for DataSHIELD
3. Prepare and upload a data set
4. Harmonise the data
5. Give permission for users to analyse data
6. Keep everything up and running!

Optionally the consortium might wish to build a catalogue and curate the metadata describing their datasets.

## Who might be involved?

- Researcher
- Consortium manager
- Consortium tech
- Local IT staff or technical experts
- Data manager / custodian


## What is it that is different about DataSHIELD and how does it work?

The key point is that DataSHIELD provides the bridge between the analyst and the data. The analyst is in one location and the data are held at other separate locations. At the analysts' location (often called "client side") the analyst can write commands in the DataSHIELD language, which is hosted in an R session local to the analyst. These DataSHIELD commands are passed to the servers at the data locations. At the data locations (often called "server side") the DataSHIELD commands are received from the analyst to run on the data that is available in a separate, isolated R session local to the data. The DataSHIELD commands contain built in safeguards that are designed to stop individual pieces of data being returned to the analyst. For example, a mean can only be calculated on more than 5 pieces of data to reduce the chances of a data item being revealed. Only commands that have been built into DataSHIELD and that have these safeguards can be run. Arbitrary R commands ("return row 6 of the data set) are simply not available. When the DataSHIELD command has been run at each location, the results are returned to the analyst (or an error message if something went wrong).

It is important to stress that DataSHIELD functions are designed to enhance privacy, but don't guarantee privacy. A determined attacker can always exploit weaknesses. There is a balance between allowing data to be used for good and the amount of restrictions around its usage. We tend to hold the view that most researchers are not wilfully malicious and as such we aim for "reasonable" measures of restriction.

DataSHIELD is different from Trusted Research Environments (TREs), which allow users to log in to an isolated platform to work on agreed data sets. Typically these are run by an institution, and when a user has logged in they have full access to a particular data set using any analysis tool. The user cannot remove results by email, FTP or cut and paste, but can take results out through an airlock where they are manually checked by a data custodian before being released.

