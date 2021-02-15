propseja tyylikomponenttiin (ks ProgessBar.jsx)
<ProgressLine percentage={percentage} />

tyylikomponentissa:
width: ${({ percentage }) => percentage}%;
(eka voisi olla myös props.percantage ilman sisimpiä aaltosulkeita)