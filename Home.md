# Paystack.Net.SDK Documentation

***

1. Transactions
   * Initalize Transaction
    ` var payStackAPI = new PayStackApi("sk_test_xxxxxxxxxx");`
     `var response = await payStackAPI.Transactions.InitializeTransaction("mark2kk@gmail.com", 50000, "Mark", "Adesina", callBackUrl);`
