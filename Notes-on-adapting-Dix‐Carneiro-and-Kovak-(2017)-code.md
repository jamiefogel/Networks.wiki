* It seems that they have the variable `idade` (age) in all years. In our data we have `fx_etaria`, which is a categorical version of age, for 1993 and earlier. I believe their `idade` variable is also categorical for <=93 and they do some recoding to get categorical age in `0b_Panel_1986_2010.do`. I think we can make their code consistent with our data by simply loading `fx_etaria` pre-1994 and then renaming it to `idade`. 
* `mmc` is their microregion code. They do some manipulating to ensure consistency over time; I'm not yet sure how this works. 
* `rtr_kume_main` is the trade shock variable that is the independent variable of interest in equation (3). It comes from the data set `Data/rtc_kume.dta`. That data set is uniquely identified by `mmc` and contains various different RTR measures. "Kume" refers to the fact that the tariff data comes from Kume et al. (2003).
  * `Data/rtc_kume.dta` is created in line 144 of `DixCarneiro_Kovak_2017/Codes_Other/figure_2.do`: `save ../Data/rtc_kume, replace`. It builds upon the following input files:
    * `../Data_Census/code_sample`. I think this is one of the files that was corrupted when trying to download the replication package, but we don't actually need it to produce `Data/rtc_kume.dta` because it is used to create `../Data/lambda` (saved on line 50 of figure_2.do), so I can just comment out lines 18-50 and load `../Data/lambda` on line 51. 
    * `../Data_Other/theta_indmatch`
    * `../Data/tariff_chg_kume`
  
  * The line: `gen rtr_kume_main = -rtc_kume_main` occurs in lots of do files
  * In figure_2.do `rtc_kume_main` is defined using `rename rtc_kume_t_theta_1990_1995 rtc_kume_main` https://github.com/jamiefogel/Networks/blob/832d4c59e0b4fcb6bd3fb292c31067d9856631c8/Code/DixCarneiro_Kovak_2017/Codes_Other/figure_2.do#L138:149. 


Breakdown of how the RTR variable is created in `figure_2.do`
1. `../Data_Census/code_sample.dta` is processed to create `../Data/lambda.dta`. This data set is uniquely identified by `mmc` and `indmatch` and contains the variable `lambda` which is the share of regional labor initially allocated to tradable industry i