# Value Error while running `torch_mle`: `ValueError: Log-likelihood is NAN on iteration 100000`

We have encountered the following error while running `torch_mle`:
```
  File "/Users/jfogel/NetworksGit/Code/Modules/torch_mle.py", line 115, in torch_mle
    raise ValueError('Log-likelihood is NAN on iteration ' + str(maxiter))

ValueError: Log-likelihood is NAN on iteration 100000
```
The issue is that at level 0 we have lots of iota-gamma cells that are empty, which breaks the likelihood. Therefore, we replace the counts in empty cells with a small positive number, which we have been calling the "bump". We do so in the following lines of `torch_mle.py`:
```   
c_bump     = .2
count_bump = .2 
    
mle_data['sum_c_ig'][mle_data['sum_c_ig']==0]            = c_bump
mle_data['sum_count_ig'][mle_data['sum_count_ig']==0]    = count_bump
```
For the Rio 2009--2012 version, we used `c_bump=0.1` and `count_bump=0.1`, however this does not appear to be working for the 3 states 2013--2016 version so I am trying 0.2 instead. We think that when we get the error `ValueError: Log-likelihood is NAN on iteration 100000` the likely solution is to increase the bump. 