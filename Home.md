Frontend

\<Link>\<Button>\</Button>\</Link>" tuottaa forwardref warningeja. Link parantaa nextin toimintaa.
-> Ratkaistu branchissa email-validation:

`const Button = React.forwardRef(({ children, type, onClick }, ref) => {`
`  if (type === 'button') {
    return (
      <StyledButton>
        type="button"
        onClick={onClick}
        ref={ref}
      >
        {children}
      </StyledButton>
    )
  }
...`


[questionId].jsx
- pieni performanceongelma: getStaticProps & getStaticPaths molemmat hakee kysymykset erikseen -> 2 backend-hakua

testit
useRouter.mockImplementation on 'voimassa' kunnes uusi mockImplementation luodaan. Testin sisällä voi käyttää useRouter.mockImplementationOnce:a, mockImplementation ajaa välillä mockImplementationOncen yli

komponenttien html:n saa konsoliin console.log(component.debug()):lla (voi olla myös component.find():lla haettu komponentin osa)

