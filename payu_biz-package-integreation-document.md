# Testing Purpose

For the testing purpose, you don't need to worry about steps. only a few steps needed.

### Please following steps

    * Install package from PYPI or clone the package from git
      * `pip install payu_biz`

    * Add the package into INSTALLED_APPS 
      * `payu_biz`

    * include `payu_biz` urls in the root urls.py
     * `url(r'^', include('payu_biz.urls')),`

    * views.py
     
      `from payu_biz.views import make_transaction
        `def home(request):
            """ DO your stuffs here and create a dictionary (key,value pair) """
             cleaned_data = {
                    'txnid': "aaaaassss", 'amount': 450000, 'productinfo': "sample_produ",
                    'firstname':"renjith", 'email': "renjithsraj@live.com", 'udf1': '', 
                    'udf2': '', 'udf3': '', 'udf4': '', 'udf5': '', 'udf6': '', 'udf7': '', 
                    'udf8': '', 'udf9': '', 'udf10': '','phone':"9746272610"
                    }
             """ Payment gate calling with provided data dict """       
             return make_transaction(cleaned_data) `
        