# Manual Artifact Extraction Lab

Dans ce lab, j'ai extrait manuellement des artifacts depuis des emails de phishing en utilisant Mozilla Thunderbird et Sublime Text 2.

---

## Email 1

**Sending Address**
![Q1]({0861070A-614E-409A-B34F-EE4EADDA4CFB}.png)

**Recipient Address**
![Q2]({0861070A-614E-409A-B34F-EE4EADDA4CFB}.png)

**Subject Line**
![Q3]({60F90A85-85CE-44A9-8BDB-EE5D6EBC1D4F}.png)

**Date & Time**
![Q4]({D204DEB9-3A45-4DDB-99CD-87059A996715}.png)

**Sending Server IP**
![Q5]({77C0C908-50BE-4D20-9F7A-F595F16CBC70}.png)

**Hostname (Reverse DNS)**
![Q6]({A70F46C5-1BE8-4A45-8D3B-36CA8C8FCDFB}.png)

**Full URL**
![Q7]({A171E567-F62F-4CEB-A830-09CED1CB337F}.png)

**Root Domain**
![Q8]({3104FC99-0B15-4F8A-A99C-F81AF8EEEE26}.png)

---

## Email 2

**Sending Address**
![Q9]({38C415AB-73DF-4F2A-A6EB-E3B3C5872BFA}.png)

**Recipient Address**
![Q10]({8248AA20-F83D-491F-AEB8-DD2CE854D707}.png)

**Subject Line**
![Q11]({2AD30DCF-331E-4FE1-B13D-6E106C59DEC7}.png)

**Date & Time**
![Q12]({F95291EB-39FF-4925-A6E1-038360120FBF}.png)

**Sending Server IP**
![Q13]({A22429D3-C14D-4A05-9AEA-556CEF2053C6}.png)

**Hostname (Reverse DNS)**
![Q14]({1AB97032-F11B-4865-9D19-338884CFFD53}.png)

**Full File Name**
![Q15]({A39D8357-19B2-48F2-BC81-06A231451249}.png)
![Q16]({3CA1D351-07E2-4BC9-B754-158EDB9A0228}.png)

**MD5 & SHA256 Hash**
![Q17]({19A2AFB5-DF35-4C1F-B824-A2F3007E4EC3}.png)

---

## Outils utilisés

- Mozilla Thunderbird
- Sublime Text 2
- whois.domaintools.com
- PowerShell (Get-FileHash)
---

## Ce que j'ai appris

- Extraire des artifacts manuellement depuis un fichier .eml
- Identifier les champs clés d'un email suspect
- Faire un Reverse DNS Lookup
- Hasher une pièce jointe avec PowerShell
- Fishtool for automatic collecting artefacts
