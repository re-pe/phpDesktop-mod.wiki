# Loading of settings

The way the modified _phpdesktop_ loads it's settings was reworked. 

Application now firstly loads chain of json files until the branch named _Settings_ was found. Each of files in the chain excepting the last one stores two values: _Path_ and _Conf_, storing the full path to the next file in the chain. File containing _Settings_ value stores full path and name of real settings file; it's "Conf" value is ignored. File with settings is exactly the same as old _settings.json_ file.