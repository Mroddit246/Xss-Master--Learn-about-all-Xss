 # XSS Methodology for Bug Bounty Hunters – Proven Methodology!
 link : https://www.youtube.com/watch?v=cRL9REGSKkM

 step 1: Collect Url : 
        echo https://www.oshi.pk/ | gau | gf xss | uro | Gxss | kxss | tee xss_output.txt

 Step 2: filter domain : 
        cat xss_output.txt | grep -oP '^URL: \K\S+' | sed 's/=.*/=/' | sort -u > final.txt

 Step 3 : loxs tools [https://github.com/coffinxp/loxs]
        mv final.txt loxs [final.txt send loxs directory] 
        python loxs.py  -> 4 -> final.txt  -> payload/xss.txt [payload add on the directory] 

        