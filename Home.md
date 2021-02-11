Frontend

\<Link>\<Button>\</Button>\</Link>" tuottaa forwardref warningeja. Link parantaa nextin toimintaa.

-> Forwardref ratkaistu branchissa email-validation (11.02):
[button.jsx](https://github.com/Devops-ohtuprojekti/DevOpsCSAOS/blob/email-validation/frontend/components/button.jsx). (Sami)

[questionId].jsx
- pieni performanceongelma: getStaticProps & getStaticPaths molemmat hakee kysymykset erikseen -> 2 backend-hakua

testit
useRouter.mockImplementation on 'voimassa' kunnes uusi mockImplementation luodaan. Testin sisällä voi käyttää useRouter.mockImplementationOnce:a, mockImplementation ajaa välillä mockImplementationOncen yli

komponenttien html:n saa konsoliin console.log(component.debug()):lla (voi olla myös component.find():lla haettu komponentin osa)

