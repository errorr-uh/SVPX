SOLVANE PARADOX — GitHub Pages frontend
Domain: cheatsreport.cv
Backend: https://elated-teal-ivgjbnjg-dpe3p5derx4v.edgeone.dev

Upload the CONTENTS of this folder to the ROOT of your GitHub repository.
Enable GitHub Pages from the main branch / root, then set Custom domain to cheatsreport.cv.
Add cheatsreport.cv to Firebase Authentication > Authorized domains.

The EdgeOne backend must be redeployed from the separate EdgeOne ZIP so its API functions include CORS for https://cheatsreport.cv. The frontend calls that existing backend; it is not a redirect.
