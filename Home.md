## EasyBudget POC

1. There are 3 fake accounts and users for Bank Hapoalim and Amex available. All required user and account fake details are located under the Models\Credentials\Data\UserProfileMock.json. Make sure that all json files are located also under your run folder (these files will not be copied automatically). 
2. In order to switch between real data providers to mock providers - modify the CreateVendorProvider factory method in ProvidersFactory class.
3. How to add a new data provider?
 1. See the HL design class diagram (vpp or pdf) located under the project folder. The PDF file is available locally only.
 2. Create a class that implements IDataProvider interface (see HapoalimDataProvider for example).
 3. Add a new provider description in the UserProfile.json\UserProfilemock.json files.
 4. Modify CreateVendorProvider factory method in order to create a new provider during loading of the data providers defined in the UserProfile.json\UserProfilemock.json.

Have fun!

 