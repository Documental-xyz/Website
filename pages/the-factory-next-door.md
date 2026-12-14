---
standalone: true
title: The Factory Next Door
slug: the-factory-next-door
projeto: The Factory Next Door
pageSettings:
  language: en
  link_pt_br: '#'
  link_en: '#'
  link_es: '#'
  animations: enable_all
  direction: left
  seoTitle: The Factory Next Door
  seoDescription: 'A neighbourhood, a factory and a dispute: maps, court records and testimonies trace Syokimau’s fight for clean air against the Endmor steel mill in Kenya.'
  seoKeywords: []
  seoImage: ''
pageTheme:
  primaryColor: '#F0E9DD'
  secondaryColor: '#EE7F6B'
  highlightColor: '#255A42'
  auxiliaryColor: '#EE7F6B'
  displayFont: https://fonts.googleapis.com/css2?family=Inter:ital,opsz,wght@0,14..32,100..900;1,14..32,100..900&family=Roboto+Slab:wght@100..900&display=swap" rel="stylesheet
  textFont: https://fonts.googleapis.com/css2?family=Inter:ital,opsz,wght@0,14..32,100..900;1,14..32,100..900&display=swap" rel="stylesheet
  spacingPatterns:
    - name: padrao
      mobile: '200'
      tablet: '200'
      desktop: '400'
pageInclude: null
modules:
  - type: MapBox
    style: mapbox://styles/pmarujo/cmwv8rgp500f401s8brkaf5yd
    token: pk.eyJ1IjoicG1hcnVqbyIsImEiOiJjbXNnM3oycjEwZGdjMndxMWF6Z2dsdjlwIn0.0qEIO9rSH6G5AFxHh3iVBQ
    centerLng: '37.002'
    centerLat: '-1.339'
    zoom: '10.17'
    bearing: '0'
    pitch: '0'
    layers: satellite
    columnAlign: left
    floatingText: false
    views:
      - id: map-1
        centerLng: '37.002'
        centerLat: '-1.339'
        zoom: '10.17'
        mobileZoom: ''
        duration: '2000'
        bearing: '0'
        pitch: '0'
        layers: satellite
        title: ''
        notes: ''
        items: []
      - id: map-2
        centerLng: '36.942'
        centerLat: '-1.372'
        zoom: '12.83'
        mobileZoom: ''
        duration: '2000'
        bearing: '0'
        pitch: '0'
        layers: satellite
        title: ''
        notes: ''
        items: []
      - id: map-3
        centerLng: '36.931'
        centerLat: '-1.371'
        zoom: '14.83'
        mobileZoom: ''
        duration: '2000'
        bearing: '0'
        pitch: '0'
        layers: satellite
        title: ''
        notes: ''
        items: []
components:
  - type: Group
    id: The Factory Next Door
    shortTitle: The Factory Next Door
    longTitle: The Factory Next Door
    description: ''
    showInMenu: true
    animations: true
    txtColor: Primary
    customTxtColor: ''
    bgColor: Highlight
    customBgColor: ''
    backgroundMedia:
      - type: backgroundImage
        imgSrc: /uploads/uzalendo-news.jpg
    overlay: light
    components:
      - type: ColumnSticky
        txtColor: ''
        bgColor: ''
        paddingTop: false
        paddingBottom: false
        layout: text-bigger
        title: THE FACTORY NEXT DOOR
        components:
          - type: Spacer
            desktop: 1000px
            tablet: 500px
            mobile: 500px
          - type: Text
            hasDropCap: false
            content: |-
              ### A neighbourhood, a factory and a dispute

              ###
          - type: Spacer
            desktop: 800px
            tablet: 400px
            mobile: 400px
          - type: Text
            hasDropCap: false
            content: "##### This story demonstrates the timeline of Syokimau's fight for clean air – tracing how a decade of regulatory failure, unchecked urban growth, and toxic factory emissions forced a residential community to take on heavy industry and demand the simple enforcement of the law."
          - type: Spacer
            desktop: 300px
            tablet: 150px
            mobile: 150px
  - type: Group
    id: 'Chapter I: Where is Syokimau?'
    shortTitle: 'Chapter I: Where is Syokimau?'
    longTitle: 'Chapter I: Where is Syokimau?'
    description: ''
    showInMenu: true
    animations: true
    txtColor: Custom
    customTxtColor: '#EE7F6Bff'
    bgColor: Primary
    customBgColor: ''
    backgroundMedia: []
    overlay: none
    components:
      - type: Spacer
        desktop: 300px
        tablet: 100px
        mobile: 100px
      - type: Columns
        paddingTop: false
        paddingBottom: false
        invertOnMobile: false
        columnsAlign: 66-33
        column1:
          components:
            - type: Text
              hasDropCap: false
              content: |-
                #### Chapter I

                # Where is Syokimau?
        column2:
          components: []
      - type: Spacer
        desktop: 200px
        tablet: 100px
        mobile: 100px
  - type: Map
    id: map-syokimau
    shortTitle: map-syokimau
    longTitle: ''
    description: ''
    showInMenu: false
    animations: true
    txtColor: Primary
    bgColor: Highlight
    components:
      - type: Spacer
        desktop: 400px
        tablet: 200px
        mobile: 200px
      - type: MapView
        txtColor: ''
        bgColor: ''
        mapView: map-1
      - type: Text
        hasDropCap: false
        content: Roughly 16 kilometers outside the Nairobi Central Business District, heading south via Mombasa Road, the blooming modern suburb of Syokimau comes into view. Syokimau inherited its name from the famous Kamba prophetess who prophesied the coming of the white settlers. Years after its establishment, it is arguable how well this modern town has lived up to its great name.
      - type: Spacer
        desktop: 800px
        tablet: 400px
        mobile: 400px
      - type: MapView
        txtColor: ''
        bgColor: ''
        mapView: map-2
      - type: Text
        hasDropCap: false
        content: Syokimau is home to a number of Nairobi dwellers, a workplace to others, or simply a stop on their way to the city's other outskirts. Situated in Mavoko, Machakos County, just south of Jomo Kenyatta International Airport and stretched along the Mombasa Road corridor, the town carries a deeply complicated history.
      - type: Spacer
        desktop: 800px
        tablet: 400px
        mobile: 400px
      - type: MapView
        txtColor: ''
        bgColor: ''
        mapView: map-3
      - type: Text
        hasDropCap: false
        content: Once a largely undeveloped area, it has grown into one of the Nairobi metropolitan areas rapidly expanding residential areas, with gated estates, apartment blocks and commercial developments spreading across the landscape.
      - type: Spacer
        desktop: 800px
        tablet: 400px
        mobile: 400px
    columnAlign: right
    floatingText: true
  - type: Group
    id: Encounter with Mutinda
    shortTitle: Encounter with Mutinda
    longTitle: Encounter with Mutinda
    description: ''
    showInMenu: false
    animations: true
    txtColor: Primary
    customTxtColor: ''
    bgColor: Highlight
    customBgColor: ''
    backgroundMedia: []
    overlay: none
    components:
      - type: Spacer
        desktop: 100px
        tablet: 50px
        mobile: 50px
      - type: Column
        paddingTop: false
        paddingBottom: false
        components:
          - type: Text
            hasDropCap: false
            content: |-
              A few Kilometres past this very town, at Signature Mall, I find John Mutinda, an environmental lead for the Syokimau Residential Association. 

              The association was created out of necessity to help homeowners advocate for issues within the estates. 

              A key issue Mr Mutinda is currently involved in advocating for is pollution complaints by residents in the area.
          - type: Spacer
            desktop: 100px
            tablet: 50px
            mobile: 50px
          - type: Pullquote
            content: Syokimau's battle on air pollution has been ongoing for almost fifteen years now.
            txtColor: '#EE7F6Bff'
            bgColor: ''
            byline: – John Mutinda, environmental lead, Syokimau Residential Association
      - type: Spacer
        desktop: 100px
        tablet: 50px
        mobile: 50px
  - type: Group
    id: 'Chapter II: Before Endmor'
    shortTitle: 'Chapter II: Before Endmor'
    longTitle: 'Chapter II: Before Endmor'
    description: ''
    showInMenu: true
    animations: true
    txtColor: Custom
    customTxtColor: '#EE7F6Bff'
    bgColor: Primary
    customBgColor: ''
    backgroundMedia: []
    overlay: none
    components:
      - type: Spacer
        desktop: 300px
        tablet: 100px
        mobile: 100px
      - type: Columns
        paddingTop: false
        paddingBottom: false
        invertOnMobile: false
        columnsAlign: 66-33
        column1:
          components:
            - type: Text
              hasDropCap: false
              content: |-
                #### Chapter II

                # Before Endmor
        column2:
          components: []
      - type: Spacer
        desktop: 200px
        tablet: 100px
        mobile: 100px
  - type: Group
    id: Chapt 2 continuation
    shortTitle: Chapt 2 continuation
    longTitle: Chapt 2 continuation
    description: ''
    showInMenu: false
    animations: true
    txtColor: Highlight
    customTxtColor: ''
    bgColor: Custom
    customBgColor: '#ffffffff'
    backgroundMedia: []
    overlay: none
    components:
      - type: Column
        paddingTop: true
        paddingBottom: false
        components:
          - type: Text
            hasDropCap: false
            content: '#### Before tracing the pollution dispute, there is another question: who was already living in Syokimau when the factory became part of the landscape?'
      - type: ImageBlock
        wideImage: false
        src: /uploads/2009.jpg
        alt: ''
        description: Satellite image, March 17th 2009. Homes already stand next to the empty plot (outlined) where the factory would later be built. © Maxar Technologies / Google Earth.
      - type: Column
        paddingTop: false
        paddingBottom: false
        components:
          - type: Text
            hasDropCap: false
            content: |-
              Historical satellite imagery reviewed for this timeline shows residential development already visible around Bustani by 2008.

              Mr. Mutinda has lived in Syokimau since 2003. He has watched the area expand in both residential homes and industrial and commercial development.
      - type: Columns
        paddingTop: false
        paddingBottom: true
        invertOnMobile: false
        columnsAlign: 33-66
        column1:
          components:
            - type: Text
              hasDropCap: false
              content: |-
                John Mutinda Mwanzia, who is now involved in environmental advocacy through the Syokimau Residents Association, told the National Environmental Tribunal that he had been a homeowner in Syokimau since 2003. 

                Court records also show that many residents began settling in the area from around 2008. One of them was Franklin Maina Gatheru, who told the Tribunal that he had settled in Bustani Villas in May 2008.
        column2:
          components:
            - type: ImageBlock
              wideImage: false
              src: /uploads/image-1-1.jpeg
              alt: ''
              description: Caption missing
  - type: Group
    id: 'Chapter III: When Endmor Appeared'
    shortTitle: 'Chapter III: When Endmor Appeared'
    longTitle: 'Chapter III: When Endmor Appeared'
    description: ''
    showInMenu: true
    animations: true
    txtColor: Custom
    customTxtColor: '#EE7F6Bff'
    bgColor: Primary
    customBgColor: ''
    backgroundMedia: []
    overlay: none
    components:
      - type: Spacer
        desktop: 300px
        tablet: 100px
        mobile: 100px
      - type: Columns
        paddingTop: false
        paddingBottom: true
        invertOnMobile: false
        columnsAlign: 66-33
        column1:
          components:
            - type: Text
              hasDropCap: false
              content: |-
                #### Chapter III

                # When Endmor Appeared
        column2:
          components: []
      - type: Spacer
        desktop: 200px
        tablet: 100px
        mobile: 100px
  - type: Group
    id: Chapt 3 continuation
    shortTitle: Chapt 3 continuation
    longTitle: Chapt 3 continuation
    description: ''
    showInMenu: false
    animations: true
    txtColor: Highlight
    customTxtColor: ''
    bgColor: Custom
    customBgColor: '#ffffffff'
    backgroundMedia: []
    overlay: none
    components:
      - type: Columns
        paddingTop: false
        paddingBottom: false
        invertOnMobile: false
        columnsAlign: 66-33
        column1:
          components:
            - type: Text
              hasDropCap: false
              content: |-
                In recent years, Syokimau has become increasingly connected to Nairobi's metropolitan economy. It is in this expansion and development that a neighbor arrived, bringing along a dispute that has since been ongoing. According to John Mutinda, the homeowners' association has been involved in a dispute with a steel milling factory, Endmor Steel Millers Ltd, since 2016. The change was not limited to individual homes.

                In October 2013, environmental authorities officially approved the site, granting Endmor Steel Millers the green light to build a complex complete with office blocks, scrap yards, and a heavy steel rolling and melting plant. Over the next few years, construction moved ahead, and by mid-2016, the factory's furnaces were officially up and running. The sequence of events was clear. A permit in late 2013, a building rising from the ground in 2014, and heavy steel production underway by 2016.
        column2:
          components:
            - type: Gallery
              description: ''
              uniqid: Gallery1
              images:
                - image: /uploads/image-2-1.jpeg
                  caption: Caption missing
                - image: /uploads/image-3-1.jpeg
                  caption: Caption missing
      - type: Compare
        imageLeft: /uploads/2014-1.jpg
        imageRight: /uploads/2016.jpg
        caption: 'Left: October 11th 2014, construction begins on the plot (outlined), beside a growing residential area. Right: September 16th 2016, the steel mill in operation next to the homes. Satellite images © Maxar Technologies / Google Earth.'
      - type: Column
        paddingTop: false
        paddingBottom: false
        components:
          - type: Text
            hasDropCap: false
            content: |-
              In the early 2010s, Endmor arrived, and the landscape began to change again. Historical satellite imagery shows a large structure taking shape on the site around 2014, its outline growing clearer with each passing month. But overhead photos only tell part of the story.

              By the middle of the decade, a full-scale steel mill was operating right in the middle of a growing neighborhood where families had already been living and building homes for years. It wasn't long before the quiet routines of the community collided with the reality of heavy industry next door, setting off a long and bitter conflict over the very air the residents breathed.
      - type: Spacer
        desktop: 100px
        tablet: 50px
        mobile: 50px
  - type: Group
    id: 'Chapter IV: The Complaints Begin'
    shortTitle: 'Chapter IV: The Complaints Begin'
    longTitle: 'Chapter IV: The Complaints Begin'
    description: ''
    showInMenu: true
    animations: true
    txtColor: Custom
    customTxtColor: '#EE7F6Bff'
    bgColor: Primary
    customBgColor: ''
    backgroundMedia: []
    overlay: none
    components:
      - type: Spacer
        desktop: 300px
        tablet: 100px
        mobile: 100px
      - type: Columns
        paddingTop: false
        paddingBottom: true
        invertOnMobile: false
        columnsAlign: 66-33
        column1:
          components:
            - type: Text
              hasDropCap: false
              content: |-
                #### Chapter IV

                # The Complaints Begin
        column2:
          components: []
      - type: Spacer
        desktop: 200px
        tablet: 100px
        mobile: 100px
  - type: Group
    id: Chapt 4 continuation
    shortTitle: Chapt 4 continuation
    longTitle: Chapt 4 continuation
    description: ''
    showInMenu: false
    animations: true
    txtColor: Highlight
    customTxtColor: ''
    bgColor: Custom
    customBgColor: '#ffffffff'
    backgroundMedia: []
    overlay: none
    components:
      - type: Column
        paddingTop: false
        paddingBottom: false
        components:
          - type: Text
            hasDropCap: false
            content: |-
              Soon after Endmor became operational, its impacts were quickly becoming noticeable to residents in the area.

              For Celwyn Kazi and her family, the change was gradual. They had moved into an estate near Gateway Mall looking for a home close to school and work. But, she recalls, the evenings began to bring a sharp pungent smell, while dark soot settled on laundry left outside. Celwyn says her mother, who had asthma, began experiencing worsening respiratory problems. The family relied on medication and made repeated trips to hospital as her condition became more difficult to manage.

              Celwyn remembers the air being particularly bad at night.
          - type: Pullquote
            content: Now from 10 at night even the quality of the air around that area is really messed up... at midnight you'll catch all those fumes coming up.
            txtColor: ''
            bgColor: ''
            byline: – Celwyn Kazi, resident
      - type: Columns
        paddingTop: false
        paddingBottom: false
        invertOnMobile: false
        columnsAlign: 66-33
        column1:
          components:
            - type: Text
              hasDropCap: false
              content: |-
                Celwyn's was not an isolated case. Her experience was similar to that of many others who expressed themselves via complaints to the homeowner's association and eventually via social media call-outs. 

                On platforms such as X, (Twitter), residents shared photographs and videos of what they said were emissions from the factory, often drawing attention to conditions they described as particularly severe at night.
        column2:
          components: []
      - type: Column
        paddingTop: false
        paddingBottom: false
        components:
          - type: HtmlEmbed
            wideHtml: false
            htmlCode: |-
              <blockquote class="twitter-tweet"><p lang="en" dir="ltr">Even after this article Endmor continues to destroy respiratory systems in Syokimau. Stop #EndmorpollutioninSyokimau @UKenyatta
               @bonifacemwangi @RailaOdinga
              @NemaKenya
              Syokimau residents complain of pollution from new steel mill https://t.co/CyDkR7NzA5 via @TheStarKenya</p>&mdash; Eliud Nkunja Imaana (@nkunjaeliud) <a href="https://x.com/nkunjaeliud/status/1073497394896138240?ref_src=twsrc%5Etfw">December 14, 2018</a></blockquote>
              <script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>
            htmlCaption: ''
          - type: HtmlEmbed
            wideHtml: false
            htmlCode: |-
              <blockquote class="twitter-tweet"><p lang="en" dir="ltr">Endmor Steel Mills mission is to end more lives. I live 500M away from the factory in Syokimau &amp;amp; the air pollution especially at night is on another level! @NemaKenya and @Machakos_Gov person are definitely compromised and won't do their jobs.</p>&mdash; Janet Ngugi (@janetngugi) <a href="https://x.com/janetngugi/status/1678205056166813702?ref_src=twsrc%5Etfw">July 10, 2023</a></blockquote>
              <script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>
            htmlCaption: ''
      - type: Column
        paddingTop: false
        paddingBottom: false
        components:
          - type: Text
            hasDropCap: false
            content: What had begun as individual household complaints was becoming a wider neighbourhood dispute. As residents recognized that informal petitions to local authorities brought no lasting relief, they organized estate associations to pool evidence and document factory emissions collectively. By 2016, residents had taken their concerns into formal legal proceedings before the National Environmental Tribunal, lodging official cases to challenge NEMA's licensing decisions and demand enforcement against non-compliant manufacturers – setting off a legal campaign that would span several years.
      - type: Spacer
        desktop: 100px
        tablet: 50px
        mobile: 50px
  - type: Group
    id: 'Chapter V: Endmor and Syokimau – A Timeline'
    shortTitle: 'Chapter V: Endmor and Syokimau – A Timeline'
    longTitle: ''
    description: ''
    showInMenu: true
    animations: true
    txtColor: Custom
    customTxtColor: '#EE7F6bff'
    bgColor: Primary
    customBgColor: ''
    backgroundMedia: []
    overlay: none
    components:
      - type: Spacer
        desktop: 300px
        tablet: 100px
        mobile: 100px
      - type: Columns
        paddingTop: false
        paddingBottom: false
        invertOnMobile: false
        columnsAlign: 66-33
        column1:
          components:
            - type: Text
              hasDropCap: false
              content: |-
                #### Chapter V

                # Endmor and Syokimau: A Timeline
        column2:
          components: []
      - type: Spacer
        desktop: 200px
        tablet: 100px
        mobile: 100px
  - type: Group
    id: Chapt 5 continuation
    shortTitle: Chapt 5 continuation
    longTitle: ''
    description: ''
    showInMenu: false
    animations: true
    txtColor: Primary
    customTxtColor: ''
    bgColor: Highlight
    customBgColor: ''
    backgroundMedia: []
    overlay: none
    components:
      - type: Column
        paddingTop: true
        paddingBottom: true
        components:
          - type: Text
            hasDropCap: false
            content: Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.
      - type: Column
        paddingTop: false
        paddingBottom: false
        components:
          - type: Timeline
            components:
              - type: TimelineBullet
                text: '2003'
                content: |-
                  **Residents settled at Syokimau in early 2000s.** John Mutinda Mwanzia later testified before the Tribunal that he had been a Syokimau homeowner since 2003.

                  sources: [Kenya Law – NET 003/2019](http://kenyalaw.org/caselaw/cases/view/209397/)
          - type: Timeline
            components:
              - type: TimelineBullet
                text: '2008'
                content: |-
                  **Mass residential settlement accelerates in Syokimau.** Residents began settling in large numbers, with estates including Bustani Villas developing in the area.

                  sources: [Kenya Law – NET 003/2019](http://kenyalaw.org/caselaw/cases/view/209397/)
          - type: Timeline
            components:
              - type: TimelineBullet
                text: 28 October 2013
                content: |-
                  **NEMA grants Endmor its EIA licence.** NEMA issued Endmor an Environmental Impact Assessment licence for installation of a steel rolling and melting plant.

                  sources: [Kenya Law – NET 003/2019](http://kenyalaw.org/caselaw/cases/view/209397/) / [NEMA EIA Study Report for Endmor Steel Millers](https://s3-eu-west-1.amazonaws.com/s3.sourceafrica.net/documents/21219/EIA-1025esml-eia-study-final.txt)
          - type: Timeline
            components:
              - type: TimelineBullet
                text: '2013'
                content: |-
                  **Endmor factory built inside Syokimau.** The timeline records the factory as being established close to residential estates, with the nearest identified structures within roughly 100–353 metres.

                  sources: [The Star – 13 July 2020](https://www.the-star.co.ke/news/2020-07-13-governor-mutua-suspends-endmor-steel-mills-licence-after-pollution-expose/) / [Google Maps](https://maps.google.com/)
          - type: Timeline
            components:
              - type: TimelineBullet
                text: 1 December 2015
                content: |-
                  **99-year leasehold formally granted on the Endmor site.** The timeline records a 99-year leasehold covering the Endmor site, including its steel mill and facilities.

                  sources: [Westminster Auctioneers – Endmor property listing](https://www.westminster.co.ke/industrial-property-syokimau-machakos-county/)
          - type: Timeline
            components:
              - type: TimelineBullet
                text: '2016'
                content: |-
                  **First formal NEMA complaint – NET 194/2016.** Syokimau residents identified Endmor as the source of pollution in a complaint to NEMA. The case was later dismissed for lack of jurisdiction.

                  sources: [The Star – 19 July 2021](https://www.the-star.co.ke/counties/2021-07-19-nema-puts-air-polluters-on-notice) / [Kenya Law – NET 003/2019](http://kenyalaw.org/caselaw/cases/view/209397/)
          - type: Timeline
            components:
              - type: TimelineBullet
                text: 2–27 October 2018
                content: |-
                  **NEMA inspection and emissions-licence controversy.** NEMA inspected Endmor amid residents’ complaints. The timeline records a subsequent Stack Emissions Licence and mitigation discussions involving NEMA, Endmor and residents.

                  sources: [Citizen TV / Newszetu – We Can't Breathe](https://newszetu.com/we-cant-breathe-plight-of-syokimau-residents-in-face-of-air-pollution/) / [Business & Human Rights Resource Centre](https://www.business-humanrights.org/en/latest-news/how-local-residents-allegedly-face-air-pollution-from-endmor-steel-millers-includes-video/)
          - type: Timeline
            components:
              - type: TimelineBullet
                text: 24 January 2019
                content: |-
                  **Inspection records emissions affecting neighbouring estates.** The timeline records NEMA inspectors observing large dark and whitish plumes escaping from the factory towards the neighbouring residential area, particularly around Bustani Villas.

                  sources: [Citizen TV / Newszetu – We Can't Breathe](https://newszetu.com/we-cant-breathe-plight-of-syokimau-residents-in-face-of-air-pollution/)
          - type: Timeline
            components:
              - type: TimelineBullet
                text: 4 February 2019
                content: |-
                  **NEMA issues a stop order against Endmor.** Endmor was directed to stop operations emitting fumes, with the order citing environmental concerns and Article 42 of the Constitution.

                  sources: [The Star – 27 August 2020](https://www.the-star.co.ke/news/2020-08-27-endmor-steel-millers-in-syokimau-closed-again-over-pollution/) / [Kenya Law – NET 003/2019](http://kenyalaw.org/caselaw/cases/view/209397/)
          - type: Timeline
            components:
              - type: TimelineBullet
                text: 5 February 2019
                content: |-
                  **Endmor files tribunal appeal – NET 003/2019.** Endmor challenged NEMA’s stop order before the National Environmental Tribunal, beginning the major legal dispute that followed.

                  sources: [Kenya Law – NET 003/2019](http://kenyalaw.org/caselaw/cases/view/209397/)
          - type: Timeline
            components:
              - type: TimelineBullet
                text: February 2019
                content: |-
                  **Residents take their complaints online.** Syokimau residents began posting photographs, videos and air-quality complaints on social media. The timeline also records Sensoto data showing PM2.5 peaks mainly between midnight and 3am.

                  sources: [X post by @mboyakwanga](https://x.com/mboyakwanga/status/1096837977634947072) / [Sensoto](https://sensoto.io/)
          - type: Timeline
            components:
              - type: TimelineBullet
                text: 18 April 2019
                content: |-
                  **Control Environmental Audit becomes contested.** Evidence presented to the Tribunal raised concerns about the adequacy of environmental monitoring, including the availability of air-quality monitoring equipment.

                  sources: [Kenya Law – NET 003/2019](http://kenyalaw.org/caselaw/cases/view/209397/) / [Office of the Auditor-General – Enforcement of Environmental Laws in Kenya](https://www.oagkenya.go.ke/wp-content/uploads/2023/01/Enforcement-of-Environmental-Laws-in-Kenya.pdf)
          - type: Timeline
            components:
              - type: TimelineBullet
                text: June–July 2019
                content: |-
                  **Technical reports are commissioned for the Tribunal.** Reports covering stack emissions, occupational air quality and environmental noise were prepared and presented as evidence in the Endmor dispute.

                  sources: [Kenya Law – NET 003/2019](http://kenyalaw.org/caselaw/cases/view/209397/)
          - type: Timeline
            components:
              - type: TimelineBullet
                text: 12 July 2020
                content: |-
                  **“We Can’t Breathe” documentary airs.** Citizen TV broadcast a documentary featuring Syokimau residents’ complaints about pollution and its reported effects on the community.

                  sources: [Citizen TV / Newszetu – We Can't Breathe](https://newszetu.com/we-cant-breathe-plight-of-syokimau-residents-in-face-of-air-pollution/) / [Business & Human Rights Resource Centre](https://www.business-humanrights.org/en/latest-news/how-local-residents-allegedly-face-air-pollution-from-endmor-steel-millers-includes-video/)
          - type: Timeline
            components:
              - type: TimelineBullet
                text: 13 July 2020
                content: |-
                  **Machakos County revokes Endmor’s licence.** The factory was shut down following the public outcry and residents’ complaints, one day after the Citizen TV exposé.

                  sources: [Nation – 13 July 2020](https://nation.africa/kenya/counties/machakos/machakos-suspends-endmor-steel-millers-licence-over-pollution-1680914) / [The Star – 13 July 2020](https://www.the-star.co.ke/news/2020-07-13-governor-mutua-suspends-endmor-steel-mills-licence-after-pollution-expose/)
          - type: Timeline
            components:
              - type: TimelineBullet
                text: 29–30 July 2020
                content: |-
                  **Provisional reopening announced.** Endmor was temporarily allowed to reopen so that mitigation measures could be tested, with a community meeting planned at Mavoko County offices.

                  sources: [Kenyans.co.ke – 29 July 2020](https://www.kenyans.co.ke/news/55267-govt-revokes-endmor-steels-license-after-citizen-tv-expose)
          - type: Timeline
            components:
              - type: TimelineBullet
                text: 27 August 2020
                content: |-
                  **Tribunal orders a second closure.** Endmor was closed again while the parties worked on an agreed methodology for assessing ambient air quality.

                  sources: [The Star – 27 August 2020](https://www.the-star.co.ke/news/2020-08-27-endmor-steel-millers-in-syokimau-closed-again-over-pollution/)
          - type: Timeline
            components:
              - type: TimelineBullet
                text: 18 December 2020
                content: |-
                  **Tribunal delivers ruling in NET 003/2019.** The Tribunal addressed the competing emissions evidence and found that emissions from Endmor’s reheating furnace included SO₂ and NO₂ above permissible levels at the time of the July 2020 assessment.

                  sources: [Kenya Law – NET 003/2019](http://kenyalaw.org/caselaw/cases/view/209397/)
          - type: Timeline
            components:
              - type: TimelineBullet
                text: June 2021
                content: |-
                  **More than 1,200 Syokimau residents sue NEMA.** Members of the Syokimau Residents Association filed a case against NEMA, arguing that the regulator had failed to stop pollution from Endmor. They sought testing for pollutants including NO₂, SO₂, particulate matter and carbon monoxide.

                  sources: [Business Daily Africa – 21 June 2021](https://www.businessdailyafrica.com/bd/news/counties/syokimau-residents-sue-nema-over-steel-milling-pollution-3444650) / [Business & Human Rights Resource Centre – 28 June 2021](https://www.business-humanrights.org/en/latest-news/kenya-locals-sue-regulatory-agency-for-failure-to-stop-endmor-steel-millers-from-allegedly-polluting-environment/)
          - type: Timeline
            components:
              - type: TimelineBullet
                text: May 2024
                content: |-
                  **Residents continue reporting exposure to air pollution.** Reports continued to document residents’ concerns about pollution in the Athi River/Syokimau area and the proximity of homes to industrial facilities.

                  sources: [The Standard – Toxic air keeps Athi River residents on edge](https://www.standardmedia.co.ke/health/amp/health-science/article/2001495154/toxic-air-keeps-athi-river-residents-on-edge) / [Earth Journalism Network – Kenya's Athi River and Air Pollution](https://earthjournalism.net/stories/kenyas-athi-river-and-air-pollution-what-is-the-truth)
          - type: Timeline
            components:
              - type: TimelineBullet
                text: January 2026
                content: |-
                  **Ironera acquires Endmor assets.** The Competition Authority approved the acquisition of Endmor Steel Millers’ assets by Ironera Steel Limited, marking the end of Endmor as an independent entity in the timeline.

                  sources: [Kenya Gazette – 23 January 2026](https://vellum.co.ke/kenya-gazette-week-ended-23rd-january-2026/)
      - type: Spacer
        desktop: 200px
        tablet: 100px
        mobile: 100px
  - type: Group
    id: Conclusion
    shortTitle: Conclusion
    longTitle: ''
    description: ''
    showInMenu: true
    animations: true
    txtColor: Secondary
    customTxtColor: ''
    bgColor: Primary
    customBgColor: ''
    backgroundMedia: []
    overlay: none
    components:
      - type: Spacer
        desktop: 300px
        tablet: 100px
        mobile: 100px
      - type: Columns
        paddingTop: true
        paddingBottom: true
        invertOnMobile: false
        columnsAlign: 66-33
        column1:
          components:
            - type: Text
              hasDropCap: false
              content: '# Conclusion'
        column2:
          components: []
      - type: Spacer
        desktop: 200px
        tablet: 100px
        mobile: 100px
  - type: Group
    id: Conclusion-continuation
    shortTitle: Conclusion-continuation
    longTitle: ''
    description: ''
    showInMenu: false
    animations: true
    txtColor: Primary
    customTxtColor: ''
    bgColor: Highlight
    customBgColor: ''
    backgroundMedia: []
    overlay: none
    components:
      - type: Spacer
        desktop: 200px
        tablet: 100px
        mobile: 100px
      - type: Column
        paddingTop: false
        paddingBottom: false
        components:
          - type: Text
            hasDropCap: false
            content: |-
              The story of the people of Syokimau is not a debate over whether factories belong in an industrial zone; it is a fundamental struggle over whether the rule of law applies when human lives are at stake. Over years of fighting toxic emissions, residents have watched their efforts stall in a cycle of court adjournments, procedural objections, and cases thrown out on technicalities. As John Mutinda Mwanzia points out, the demand from the Syokimau Residents Association has never been for special treatment – they simply want the law followed and Article 43 of the Constitution upheld.

              For families living in estates like Bustani, Sawada, and Albani Heights, official inaction carries a heavy price. Residents like Celwyn Kazi describe a reality where heavy metal foundries release thick fumes under the cover of night, forcing families into constant hospital visits for respiratory illnesses while doctor after doctor explicitly attributes their declining health to the surrounding air. What makes the situation so frustrating is not just the presence of industry, but the breakdown of basic government oversight. Regulatory agencies have issued stop orders and local authorities have briefly shut plants down, yet factories quietly resume operation without explanation, leaving complainants entirely in the dark. Meanwhile, the same government continues to issue residential permits, allowing housing to expand right up to factory fences without requiring spatial planning, adequate drainage, or strict air quality checks.

              By early 2026, corporate restructurings and asset sales have shifted the legal landscape once again. Yet for the community, a new name on a factory gate changes nothing about the air they breathe at night. Environmental litigation requires expensive scientific testing that ordinary citizens are forced to fund themselves, while regulatory bodies fail to conduct the necessary ambient monitoring. Until state agencies stop allowing procedural technicalities to trump public health and begin holding heavy industrial polluters strictly accountable, the people of Syokimau remain trapped in a system where the basic right to a clean and healthy environment is promised on paper, but denied in their everyday lives.
      - type: Spacer
        desktop: 200px
        tablet: 100px
        mobile: 100px
  - type: Group
    id: About the project
    shortTitle: About the project
    longTitle: ''
    description: ''
    showInMenu: true
    animations: true
    txtColor: Highlight
    customTxtColor: ''
    bgColor: Secondary
    customBgColor: ''
    backgroundMedia: []
    overlay: none
    components:
      - type: Columns
        paddingTop: false
        paddingBottom: false
        invertOnMobile: false
        columnsAlign: 66-33
        column1:
          components:
            - type: Text
              hasDropCap: false
              content: |-
                #### **About the project** 



                Lorem ipsum dolor sit amet, consectetur adipiscing elit. Integer posuere erat a ante venenatis dapibus, posuere velit aliquet. Cras mattis consectetur purus sit amet fermentum. Donec ullamcorper nulla non metus auctor fringilla. Vestibulum id ligula porta felis euismod semper. Maecenas sed diam eget risus varius blandit sit amet non magna. Nullam quis risus eget urna mollis ornare vel eu leo.
        column2:
          components:
            - type: Text
              hasDropCap: false
              content: |-
                #### **Credits**

                ##### Investigation by Fredah Kanampiu
      - type: Columns
        paddingTop: false
        paddingBottom: false
        invertOnMobile: false
        columnsAlign: 66-33
        column1:
          components:
            - type: Text
              hasDropCap: false
              content: |-
                **This geo-story was powered by Documental.**

                **A free, open-source platform for building geo-stories that combine maps, documents, images and testimonies. Anyone can install, update, use, copy, study, modify and redistribute it.**
            - type: Spacer
              desktop: 50px
              tablet: 25px
              mobile: 25px
            - type: Button
              link:
                url: https://documental.xyz/homeeng/
                target: _self
                text: Download Documental
              icon: ''
              size: ''
        column2:
          components: []
---
