# Project TODO List

## Phase 1: Research & Data Collection
- [ ] Research and compile accurate list of US presidents from Hoover to present with exact years in office
  
  ### Verification Methodology:
  - **Primary Sources**: 
    - National Archives (archives.gov) - Official presidential records
    - White House Historical Association (whitehousehistory.org) - Authoritative presidential history
    - Library of Congress (loc.gov) - Official government records
  
  - **Cross-Reference Points**:
    - Exact inauguration dates (January 20th or other if special circumstances)
    - End of term dates (resignation, death, or term completion)
    - Presidential number (31st through 47th)
    - Full legal names and commonly used names
  
  - **Special Cases to Verify**:
    - FDR's four terms (only president to serve more than two)
    - JFK's assassination date (November 22, 1963)
    - Nixon's resignation date (August 9, 1974)
    - Ford's unelected succession
    - Trump's non-consecutive terms (45th and 47th)
  
  ### Presidential Data Verification:
  - [ ] Verify Herbert Hoover: 1929-1933 (31st President)
  - [ ] Verify Franklin D. Roosevelt: 1933-1945 (32nd President, 4 terms)
  - [ ] Verify Harry S. Truman: 1945-1953 (33rd President, succeeded FDR)
  - [ ] Verify Dwight D. Eisenhower: 1953-1961 (34th President)
  - [ ] Verify John F. Kennedy: 1961-1963 (35th President, assassinated)
  - [ ] Verify Lyndon B. Johnson: 1963-1969 (36th President, succeeded JFK)
  - [ ] Verify Richard Nixon: 1969-1974 (37th President, resigned)
  - [ ] Verify Gerald Ford: 1974-1977 (38th President, never elected)
  - [ ] Verify Jimmy Carter: 1977-1981 (39th President)
  - [ ] Verify Ronald Reagan: 1981-1989 (40th President)
  - [ ] Verify George H.W. Bush: 1989-1993 (41st President)
  - [ ] Verify Bill Clinton: 1993-2001 (42nd President)
  - [ ] Verify George W. Bush: 2001-2009 (43rd President)
  - [ ] Verify Barack Obama: 2009-2017 (44th President)
  - [ ] Verify Donald Trump (45th): 2017-2021 (45th President, first term)
  - [ ] Verify Joe Biden: 2021-2025 (46th President)
  - [ ] Verify Donald Trump (47th): 2025-2029 (47th President, second term)
  
  ### Data Format Template:
  ```
  {
    "number": 31,
    "name": "Herbert Clark Hoover",
    "displayName": "Herbert Hoover",
    "startDate": "March 4, 1929",
    "endDate": "March 4, 1933",
    "yearsDisplay": "1929-1933",
    "party": "Republican",
    "notes": ""
  }
  ```

## Phase 2: Image Sourcing
- [ ] Source presidential portrait images (official portraits or public domain photos)
  - [ ] Find high-resolution images for each president
  - [ ] Verify image licensing and attribution requirements
  - [ ] Download and optimize images for web use
  - [ ] Create consistent image dimensions/aspect ratios

## Phase 3: Development
- [ ] Create HTML/CSS layout for grid display of presidents
  - [ ] Set up basic HTML structure
  - [ ] Implement CSS Grid or Flexbox layout
  - [ ] Style president cards (image, name, years)
  - [ ] Add typography and color scheme

## Phase 4: Responsive Design
- [ ] Implement responsive design for different screen sizes
  - [ ] Mobile layout (single column)
  - [ ] Tablet layout (2-3 columns)
  - [ ] Desktop layout (4-5 columns)
  - [ ] Test on various devices and browsers

## Phase 5: Interactivity
- [ ] Add interactive features (hover effects, click for details)
  - [ ] Hover effects for president cards
  - [ ] Optional: Click to show additional information
  - [ ] Smooth transitions and animations
  - [ ] Keyboard navigation support

## Phase 6: Special Considerations
- [ ] Include separate entry for Trump's second term (2025-2029)
  - [ ] Differentiate between 45th and 47th presidency
  - [ ] Consider visual indicator for non-consecutive terms
  - [ ] Update portrait if different from first term

## Phase 7: Quality Assurance
- [ ] Verify all information for accuracy before finalizing
  - [ ] Cross-reference dates with multiple sources
  - [ ] Proofread all text content
  - [ ] Test all interactive features
  - [ ] Validate HTML and CSS
  - [ ] Check accessibility standards
  - [ ] Performance optimization

## Additional Enhancements (Optional)
- [ ] Add party affiliation indicators (Democrat/Republican)
- [ ] Include vice presidents
- [ ] Add notable achievements or historical context
- [ ] Implement search or filter functionality
- [ ] Create print-friendly version