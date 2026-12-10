---
layout: project
title: ENGRD 2020 Portfolio Project
description: Truss design
image: /assets/images/final-drawings.png
technologies:
featured: true   # change to true to always show this project on your home page
detail: <b>1). Establish design requirements</b><p>We are tasked to design a truss with the following requirements:</p>
    <ul>
    <li>L = 12 m</li>
    <li>width = 2.0 m</li>
    <li>2.0 &le; h &le; 3.0 m</li>
    <li>Factor of safety &ge; 2.0</li>
    <li>Maximum vertical deflection &le; 25 mm</li>
    <li>Supports - pin, roller</li>
    <li>Structure - planar; rigid; symmetrical about centerline; pin-jointed truss</li>
    <li>Loading conditions:</li>
    <ul style="list-style-type circle;">
      <li>Uniformly distributed load of 30 kN</li>
      <li>Loading transferred symmetrically to 2 longitudinal trusses</li>
    </ul>
    <li>Goal - minimize total weight</li>
  </ul>
  <br><br><p><b>2). Propose potential designs</b></p>
  <img src="/workspaces/portfolio/assets/images/initial-sketches.png" alt="{{ page.imagealt1 }}">
  
  <br><br><p>I chose the first design due to the fewer number of beams, potentially reducing cost and calculations. I set h to be 2.5 m, which is in the desired range of 2-3.</p>
  <br><br><p><b>3). Draw FBD's of overall design and internal loads.</b></p>
  <p>We assume the weights of the members can be modeled as being distributed evenly to the pins at each end.</p>
  <img src="/workspaces/portfolio/assets/images/fbds.png" alt="{{ page.imagealt2 }}"> <br>
  
  <br><br><p><b>4). Find lengths and weights of each member, leaving weight as a variable to be set at the end based on chosen material and cross section.</b></p>
  <p>Use W = ρgAL, and set w = ρgA, which we assume to be the same for each member.</p>
  <table>
  <thead>
    <tr>
      <th>Member</th>
      <th>L (m)</th>
      <th>W (kN)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>AB, BC</td>
      <td>6.0</td>
      <td>6w</td>
    </tr>
    <tr>
      <td>AD, CF</td>
      <td>2.5</td>
      <td>2.5w</td>
    </tr>
    <tr>
      <td>BD, BF</td>
      <td>6.5</td>
      <td>6.5w</td>
    </tr>
    <tr>
      <td>DE, EF</td>
      <td>6.129</td>
      <td>6.129w</td>
    </tr>
    <tr>
      <td>BE</td>
      <td>1.25</td>
      <td>1.25w</td>
    </tr>
  </tbody>
  </table>

  <br><br><p><b>5). Analyze truss and solve for internal loads.</b></p>
  <ul>
    <li>Identify zero force members from FBD - AB and BC</li>
    <li>By symmetry, F<sub>1</sub> = F<sub>3</sub>, F<sub>BD</sub> = F<sub>BF</sub> ..., so we only need to solve for one side.</li>
    <li>Since there are two trusses, each bears 15 kN, so ωL = 15 kN</li>
  </ul>
  <p>Find reactions at boundaries (roller, pin).</p>
  <img src="/workspaces/portfolio/assets/images/boundary-reactions.png" alt="{{ page.imagealt3 }}">
  <br><br><p>Find reactions at deck (F<sub>1</sub>, F<sub>2</sub>). Use superposition to analyze beam bending of each reaction, then use the compatibility condition that B does not deflect due to the middle support. </p>
  <img src="/workspaces/portfolio/assets/images/deck-reactions.png" alt="{{ page.imagealt4 }}">
  
  <p>*Notice that E and I cancel out, meaning the material of the deck does not impact load distribution.</p>
  <p>Find internal forces by analyzing each joint. </p>
  <img src="/workspaces/portfolio/assets/images/truss-analysis.png" alt="{{ page.imagealt5 }}"> <br><br>
  <table>
  <thead>
    <tr>
      <th>Member</th>
      <th>|F<sub>internal</sub>| (kN)</th>
      <th>Tension or Compression</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>AB, BC</td>
      <td>0</td>
      <td>N/A</td>
    </tr>
    <tr>
      <td>AD, CF</td>
      <td>2.81 + 4.25w</td>
      <td>Compression</td>
    </tr>
    <tr>
      <td>BD, BF</td>
      <td>24.38 + 51.69w</td>
      <td>Compression</td>
    </tr>
    <tr>
      <td>DE, EF</td>
      <td>22.98 + 48.73w</td>
      <td>Tension</td>
    </tr>
    <tr>
      <td>BE</td>
      <td>9.38 + 26.63w</td>
      <td>Tension</td>
    </tr>
  </tbody>
  </table>

  <br><br><p><b>6). Find design constraints</b></p>
  <p>Find yield conditions. All internal forces are in the form F<sub>0</sub> + kρgA.</p>
  <img src="/workspaces/portfolio/assets/images/yield-analysis.png" alt="{{ page.imagealt6 }}">
  <br><br><p>Find buckling conditions.</p>
  <img src="/workspaces/portfolio/assets/images/buckling-analysis.png" alt="{{ page.imagealt7 }}">
  <br><br><p>Find deflection condition using unit load method.</p>
  <img src="/workspaces/portfolio/assets/images/deflection-analysis.png" alt="{{ page.imagealt8 }}"> <br><br>
  <table>
  <thead>
    <tr>
      <th>Member</th>
      <th>Constraint</th>
      <th>Minimum Cross Section Area (m<sup>2</sup>)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>AD, CF</td>
      <td>Yield</td>
      <td>
        <math>
          <mfrac>
          <mrow><mi>5620</mi></mrow>
          <mrow><msub><mi>σ</mi><mi>y</mi></msub><mo>-</mo><mi>8.5ρg</mi></mrow>
          </mfrac>
        </math></td>
    </tr>
    <tr>
      <td>BD, BF</td>
      <td>Yield</td>
      <td>
        <math>
          <mfrac>
          <mrow><mi>48750</mi></mrow>
          <mrow><msub><mi>σ</mi><mi>y</mi></msub><mo>-</mo><mi>103.37ρg</mi></mrow>
          </mfrac>
        </math></td>
    </tr>
    <tr>
      <td>DE, EF</td>
      <td>Yield</td>
      <td>
        <math>
          <mfrac>
          <mrow><mi>45970</mi></mrow>
          <mrow><msub><mi>σ</mi><mi>y</mi></msub><mo>-</mo><mi>97.47ρg</mi></mrow>
          </mfrac>
        </math></td>
    </tr>
    <tr>
      <td>BE</td>
      <td>Yield</td>
      <td>
        <math>
          <mfrac>
          <mrow><mi>18750</mi></mrow>
          <mrow><msub><mi>σ</mi><mi>y</mi></msub><mo>-</mo><mi>53.27ρg</mi></mrow>
          </mfrac>
        </math></td>
    </tr>
    <tr>
      <td>AD, CF</td>
      <td>Buckling</td>
      <td>
        <math>
          <mfrac>
          <mrow><mi>8.5ρg + </mi>
            <msqrt><mrow><mn>72.25</mn><msup><mi>ρ</mi><mn>2</mn></msup><msup><mi>g</mi><mn>2</mn></msup>
            <mo>+</mo><mn>3597</mn><msup><mi>π</mi><mn>2</mn></msup><mi>Eβ</mi></mrow></msqrt>
          </mrow>
          <mrow><mi>0.32</mi><msup><mi>π</mi><mn>2</mn></msup><mi>Eβ</mi></mrow>
          </mfrac>
        </math></td>
    </tr>
    <tr>
      <td>BD, BF</td>
      <td>Buckling</td>
      <td>
        <math>
          <mfrac>
          <mrow><mi>103.38ρg + </mi>
            <msqrt><mrow><mn>10687.42</mn><msup><mi>ρ</mi><mn>2</mn></msup><msup><mi>g</mi><mn>2</mn></msup>
            <mo>+</mo><mn>4616</mn><msup><mi>π</mi><mn>2</mn></msup><mi>Eβ</mi></mrow></msqrt>
          </mrow>
          <mrow><mi>0.047</mi><msup><mi>π</mi><mn>2</mn></msup><mi>Eβ</mi></mrow>
          </mfrac>
        </math></td>
    </tr>
    <tr>
      <td>All</td>
      <td>Deflection</td>
      <td>
        <math>
          <mfrac>
            <mrow><mi>1538000</mi></mrow>
            <mrow><mi>0.025E - 3278ρg</mi></mrow>
          </mfrac>
        </math>
      </td>
    </tr>
  </tbody>
  </table>

  <br><br><p><b>7). Test potential materials and cross sections and compare total weights.</b></p>
  <p>We consider three potential materials - steel, aluminum, and timber.</p>
  <p>We decide between a hollow circular tube and square tube, which both optimize weight over solid cross sections. Both have similar bending moments of inertia, so we choose the square tube due to flat faces and easier connections. We choose a radius to thickness ratio of 40, corresponding to a β value of around 1.67. 
    However, for timber beams specifically, thin-walled tubes is impractical, so we will consider a full square beam (β = 1/12).
  </p>
  <p>Find minimum cross section area by testing all constraints for all members and finding the largest value. Find the total weight by summing W = ρgAL for all members, remembering to count double to account for both trusses.</p>
  <p><b>Structural Steel (ASTM-A36):</b></p>
  <table>
  <thead>
    <tr>
      <th>Member</th>
      <th>Constraint</th>
      <th>Minimum Cross Section Area (m<sup>2</sup>)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>AD, CF</td>
      <td>Yield</td>
      <td>2.25 x 10<sup>-5</sup></td>
    </tr>
    <tr>
      <td>BD, BF</td>
      <td>Yield</td>
      <td>2.01 x 10<sup>-4</sup></td>
    </tr>
    <tr>
      <td>DE, EF</td>
      <td>Yield</td>
      <td>1.90 x 10<sup>-4</sup></td>
    </tr>
    <tr>
      <td>BE</td>
      <td>Yield</td>
      <td>7.63 x 10<sup>-5</sup></td>
    </tr>
    <tr>
      <td>AD, CF</td>
      <td>Buckling</td>
      <td>1.04 x 10<sup>-4</sup></td>
    </tr>
    <tr>
      <td>BD, BF</td>
      <td>Buckling</td>
      <td>8.49 x 10<sup>-4</sup></td>
    </tr>
    <tr>
      <td>All</td>
      <td>Deflection</td>
      <td>3.24 x 10<sup>-4</sup></td>
    </tr>
  </tbody>
  </table> <br>
  
  <p><b>Aluminum (1100-H14):</b></p>
  <table>
  <thead>
    <tr>
      <th>Member</th>
      <th>Constraint</th>
      <th>Minimum Cross Section Area (m<sup>2</sup>)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>AD, CF</td>
      <td>Yield</td>
      <td>5.93 x 10<sup>-5</sup></td>
    </tr>
    <tr>
      <td>BD, BF</td>
      <td>Yield</td>
      <td>5.28 x 10<sup>-4</sup></td>
    </tr>
    <tr>
      <td>DE, EF</td>
      <td>Yield</td>
      <td>4.97 x 10<sup>-4</sup></td>
    </tr>
    <tr>
      <td>BE</td>
      <td>Yield</td>
      <td>2.00 x 10<sup>-4</sup></td>
    </tr>
    <tr>
      <td>AD, CF</td>
      <td>Buckling</td>
      <td>1.75 x 10<sup>-4</sup></td>
    </tr>
    <tr>
      <td>BD, BF</td>
      <td>Buckling</td>
      <td>1.40 x 10<sup>-3</sup></td>
    </tr>
    <tr>
      <td>All</td>
      <td>Deflection</td>
      <td>9.25 x 10<sup>-4</sup></td>
    </tr>
  </tbody>
  </table> <br>

  <p><b>Timber (Douglas Fir):</b></p>
  <table>
  <thead>
    <tr>
      <th>Member</th>
      <th>Constraint</th>
      <th>Minimum Cross Section Area (m<sup>2</sup>)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>AD, CF</td>
      <td>Yield</td>
      <td>5.62 x 10<sup>-5</sup></td>
    </tr>
    <tr>
      <td>BD, BF</td>
      <td>Yield</td>
      <td>4.90 x 10<sup>-4</sup></td>
    </tr>
    <tr>
      <td>DE, EF</td>
      <td>Yield</td>
      <td>4.62 x 10<sup>-4</sup></td>
    </tr>
    <tr>
      <td>BE</td>
      <td>Yield</td>
      <td>1.88 x 10<sup>-4</sup></td>
    </tr>
    <tr>
      <td>AD, CF</td>
      <td>Buckling</td>
      <td>1.82 x 10<sup>-3</sup></td>
    </tr>
    <tr>
      <td>BD, BF</td>
      <td>Buckling</td>
      <td>1.50 x 10<sup>-2</sup></td>
    </tr>
    <tr>
      <td>All</td>
      <td>Deflection</td>
      <td>4.96 x 10<sup>-3</sup></td>
    </tr>
  </tbody>
  </table> 
  <p>*Interestingly, the timber is slightly more resistant to yielding compared to the aluminum since it does not have a yield strength in the textbook, forcing ultimate strength to be used instead. However, it is less resistant to deflection and buckling due to a low modulus of elasticity.</p><br>

  <p><b>Material Evaluation:</b></p>
  <table>
  <thead>
    <tr>
      <th>Material</th>
      <th>Cross Section Area (m<sup>2</sup>)</th>
      <th>Limiting Constraint</th>
      <th>Total Weight (N)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Steel</td>
      <td>8.49 x 10<sup>-4</sup></td>
      <td>BD, BF Buckling</td>
      <td>5690</td>
    </tr>
    <tr>
      <td>Aluminum</td>
      <td>1.40 x 10<sup>-3</sup></td>
      <td>BD, BF Buckling</td>
      <td>3235</td>
    </tr>
    <tr>
      <td>Timber</td>
      <td>1.50 x 10<sup>-2</sup></td>
      <td>Deflection</td>
      <td>6012</td>
    </tr>
  </tbody>
  </table>
  
  <br><br><p><b>8). Final Design Presentation</b></p>
  <p>We choose the material resulting in the least total weight, aluminum. This design minimizes total weight, so stability could be improved by increasing the thickness of the members or adding more members.
    Also, since buckling in beams BD and BF governs the minimum cross section area, other beams could potentially be resized to further optimize weight. </p>
  <img src="/workspaces/portfolio/assets/images/final-drawings.png" alt="{{ page.imagealt9 }}">
  <br><br><p><b>Final design total weights of two trusses - 3235 N</b></p>
  <p><b>Total mass of two trusses - 330 kg</b></p>


image1: /assets/images/initial-sketches.png
imagealt1: initial sketches
image2: /assets/images/fbds.png
imagealt2: fbds
image3: /assets/images/boundary-reactions.png
imagealt3: boundary reactions
image4: /assets/images/deck-reactions.png
imatealt4: deck reactions
image5: /assets/images/truss-analysis.png
imagealt5: truss analysis
image6: /assets/images/yield-analysis.png
imagealt6: yield analysis
image7: /assets/images/buckling-analysis.png
imagealt7: buckling analysis
image8: /assets/images/deflection-analysis.png
imagealt8: deflection analysis
image9: /assets/images/final-drawings.png
imagealt9: final drawings
---

<!--
  <table>
  <thead>
    <tr>
      <th>Member</th>
      <th>L (m)</th>
      <th>W (kN)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>AB, BC</td>
      <td>6.0</td>
      <td>6w</td>
    </tr>
    <tr>
      <td>AD, CF</td>
      <td>2.5</td>
      <td>2.5w</td>
    </tr>
    <tr>
      <td>BD, BF</td>
      <td>6.5</td>
      <td>6.5w</td>
    </tr>
    <tr>
      <td>DE, EF</td>
      <td>6.129</td>
      <td>6.129w</td>
    </tr>
    <tr>
      <td>BE</td>
      <td>1.25</td>
      <td>1.25w</td>
    </tr>
  </tbody>
  </table>

  <br><br><p><b>5). Analyze truss and solve for internal loads.</b></p>
  <ul>
    <li>Identify zero force members from FBD: AB and BC</li>
    <li>By symmetry, F<sub>1</sub> = F<sub>3</sub>, F<sub>BD</sub> = F<sub>BF</sub> ..., so we only need to solve for one side.</li>
    <li>Since there are two trusses, each bears 15 kN, so ωL = 15 kN</li>
  </ul>
  <p>Find reactions at boundaries (roller, pin).</p>
  <img src="{{ page.image3 | relative_url }}" alt="{{ page.imagealt3 }}">
  <br><br><p>Find reactions at deck (F<sub>1</sub>, F<sub>2</sub>). Use superposition to analyze beam bending of each reaction, then use the compatibility condition that B does not deflect due to the middle support. </p>
  <img src="{{ page.image4 | relative_url }}" alt="{{ page.imagealt4 }}">
  {{ content }}
  <p>*Notice that E and I cancel out, meaning the material of the deck does not impact load distribution.</p>
  <p>Find internal forces by analyzing each joint. </p>
  <img src="{{ page.image5 | relative_url }}" alt="{{ page.imagealt5 }}"> <br><br>
  <table>
  <thead>
    <tr>
      <th>Member</th>
      <th>|F<sub>internal</sub>| (kN)</th>
      <th>Tension or Compression</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>AB, BC</td>
      <td>0</td>
      <td>N/A</td>
    </tr>
    <tr>
      <td>AD, CF</td>
      <td>2.81 + 4.25w</td>
      <td>Compression</td>
    </tr>
    <tr>
      <td>BD, BF</td>
      <td>24.38 + 51.69w</td>
      <td>Compression</td>
    </tr>
    <tr>
      <td>DE, EF</td>
      <td>22.98 + 48.73w</td>
      <td>Tension</td>
    </tr>
    <tr>
      <td>BE</td>
      <td>9.38 + 26.63w</td>
      <td>Tension</td>
    </tr>
  </tbody>
  </table>

  <br><br><p><b>6). Find design constraints</b></p>
  <p>Find yield conditions. All internal forces are in the form F<sub>0</sub> + kρgA.</p>
  <img src="{{ page.image6 | relative_url }}" alt="{{ page.imagealt6 }}">
  <br><br><p>Find buckling conditions.</p>
  <img src="{{ page.image7 | relative_url }}" alt="{{ page.imagealt7 }}">
  <br><br><p>Find deflection condition using unit load method.</p>
  <img src="{{ page.image8 | relative_url }}" alt="{{ page.imagealt8 }}"> <br><br>
  <table>
  <thead>
    <tr>
      <th>Member</th>
      <th>Constraint</th>
      <th>Minimum Cross Section Area (m<sup>2</sup>)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>AD, CF</td>
      <td>Yield</td>
      <td>
        <math>
          <mfrac>
          <mrow><mi>5620</mi></mrow>
          <mrow><msub><mi>σ</mi><mi>y</mi></msub><mo>-</mo><mi>8.5ρg</mi></mrow>
          </mfrac>
        </math></td>
    </tr>
    <tr>
      <td>BD, BF</td>
      <td>Yield</td>
      <td>
        <math>
          <mfrac>
          <mrow><mi>48750</mi></mrow>
          <mrow><msub><mi>σ</mi><mi>y</mi></msub><mo>-</mo><mi>103.37ρg</mi></mrow>
          </mfrac>
        </math></td>
    </tr>
    <tr>
      <td>DE, EF</td>
      <td>Yield</td>
      <td>
        <math>
          <mfrac>
          <mrow><mi>45970</mi></mrow>
          <mrow><msub><mi>σ</mi><mi>y</mi></msub><mo>-</mo><mi>97.47ρg</mi></mrow>
          </mfrac>
        </math></td>
    </tr>
    <tr>
      <td>BE</td>
      <td>Yield</td>
      <td>
        <math>
          <mfrac>
          <mrow><mi>18750</mi></mrow>
          <mrow><msub><mi>σ</mi><mi>y</mi></msub><mo>-</mo><mi>53.27ρg</mi></mrow>
          </mfrac>
        </math></td>
    </tr>
    <tr>
      <td>AD, CF</td>
      <td>Buckling</td>
      <td>
        <math>
          <mfrac>
          <mrow><mi>8.5ρg + </mi>
            <msqrt><mrow><mn>72.25</mn><msup><mi>ρ</mi><mn>2</mn></msup><msup><mi>g</mi><mn>2</mn></msup>
            <mo>+</mo><mn>3597</mn><msup><mi>π</mi><mn>2</mn></msup><mi>Eβ</mi></mrow></msqrt>
          </mrow>
          <mrow><mi>0.32</mi><msup><mi>π</mi><mn>2</mn></msup><mi>Eβ</mi></mrow>
          </mfrac>
        </math></td>
    </tr>
    <tr>
      <td>BD, BF</td>
      <td>Buckling</td>
      <td>
        <math>
          <mfrac>
          <mrow><mi>103.38ρg + </mi>
            <msqrt><mrow><mn>10687.42</mn><msup><mi>ρ</mi><mn>2</mn></msup><msup><mi>g</mi><mn>2</mn></msup>
            <mo>+</mo><mn>4616</mn><msup><mi>π</mi><mn>2</mn></msup><mi>Eβ</mi></mrow></msqrt>
          </mrow>
          <mrow><mi>0.047</mi><msup><mi>π</mi><mn>2</mn></msup><mi>Eβ</mi></mrow>
          </mfrac>
        </math></td>
    </tr>
    <tr>
      <td>All</td>
      <td>Deflection</td>
      <td>
        <math>
          <mfrac>
            <mrow><mi>1538000</mi></mrow>
            <mrow><mi>0.025E - 3278ρg</mi></mrow>
          </mfrac>
        </math>
      </td>
    </tr>
  </tbody>
  </table>

  <br><br><p><b>7). Test potential materials and cross sections and compare total weights.</b></p>
  <p>We consider three potential materials: steel, aluminum, and timber.</p>
  <p>We decide between a hollow circular tube and square tube, which both optimize weight over solid cross sections. Both have similar bending moments of inertia, so we choose the square tube due to flat faces and easier connections. We choose a radius to thickness ratio of 40, corresponding to a β value of around 1.67. 
    However, for timber beams specifically, thin-walled tubes is impractical, so we will consider a full square beam (β = 1/12).
  </p>
  <p>Find minimum cross section area by testing all constraints for all members and finding the largest value. Find the total weight by summing W = ρgAL for all members, remembering to count double to account for both trusses.</p>
  <p><b>Structural Steel (ASTM-A36):</b></p>
  <table>
  <thead>
    <tr>
      <th>Member</th>
      <th>Constraint</th>
      <th>Minimum Cross Section Area (m<sup>2</sup>)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>AD, CF</td>
      <td>Yield</td>
      <td>2.25 x 10<sup>-5</sup></td>
    </tr>
    <tr>
      <td>BD, BF</td>
      <td>Yield</td>
      <td>2.01 x 10<sup>-4</sup></td>
    </tr>
    <tr>
      <td>DE, EF</td>
      <td>Yield</td>
      <td>1.90 x 10<sup>-4</sup></td>
    </tr>
    <tr>
      <td>BE</td>
      <td>Yield</td>
      <td>7.63 x 10<sup>-5</sup></td>
    </tr>
    <tr>
      <td>AD, CF</td>
      <td>Buckling</td>
      <td>1.04 x 10<sup>-4</sup></td>
    </tr>
    <tr>
      <td>BD, BF</td>
      <td>Buckling</td>
      <td>8.49 x 10<sup>-4</sup></td>
    </tr>
    <tr>
      <td>All</td>
      <td>Deflection</td>
      <td>3.24 x 10<sup>-4</sup></td>
    </tr>
  </tbody>
  </table> <br>
  
  <p><b>Aluminum (1100-H14):</b></p>
  <table>
  <thead>
    <tr>
      <th>Member</th>
      <th>Constraint</th>
      <th>Minimum Cross Section Area (m<sup>2</sup>)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>AD, CF</td>
      <td>Yield</td>
      <td>5.93 x 10<sup>-5</sup></td>
    </tr>
    <tr>
      <td>BD, BF</td>
      <td>Yield</td>
      <td>5.28 x 10<sup>-4</sup></td>
    </tr>
    <tr>
      <td>DE, EF</td>
      <td>Yield</td>
      <td>4.97 x 10<sup>-4</sup></td>
    </tr>
    <tr>
      <td>BE</td>
      <td>Yield</td>
      <td>2.00 x 10<sup>-4</sup></td>
    </tr>
    <tr>
      <td>AD, CF</td>
      <td>Buckling</td>
      <td>1.75 x 10<sup>-4</sup></td>
    </tr>
    <tr>
      <td>BD, BF</td>
      <td>Buckling</td>
      <td>1.40 x 10<sup>-3</sup></td>
    </tr>
    <tr>
      <td>All</td>
      <td>Deflection</td>
      <td>9.25 x 10<sup>-4</sup></td>
    </tr>
  </tbody>
  </table> <br>

  <p><b>Timber (Douglas Fir):</b></p>
  <table>
  <thead>
    <tr>
      <th>Member</th>
      <th>Constraint</th>
      <th>Minimum Cross Section Area (m<sup>2</sup>)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>AD, CF</td>
      <td>Yield</td>
      <td>5.62 x 10<sup>-5</sup></td>
    </tr>
    <tr>
      <td>BD, BF</td>
      <td>Yield</td>
      <td>4.90 x 10<sup>-4</sup></td>
    </tr>
    <tr>
      <td>DE, EF</td>
      <td>Yield</td>
      <td>4.62 x 10<sup>-4</sup></td>
    </tr>
    <tr>
      <td>BE</td>
      <td>Yield</td>
      <td>1.88 x 10<sup>-4</sup></td>
    </tr>
    <tr>
      <td>AD, CF</td>
      <td>Buckling</td>
      <td>1.82 x 10<sup>-3</sup></td>
    </tr>
    <tr>
      <td>BD, BF</td>
      <td>Buckling</td>
      <td>1.50 x 10<sup>-2</sup></td>
    </tr>
    <tr>
      <td>All</td>
      <td>Deflection</td>
      <td>4.96 x 10<sup>-3</sup></td>
    </tr>
  </tbody>
  </table> 
  <p>*Interestingly, the timber is slightly more resistant to yielding compared to the aluminum since it does not have a yield strength in the textbook, forcing ultimate strength to be used instead. However, it is less resistant to deflection and buckling due to a low modulus of elasticity.</p><br>

  <p><b>Material Evaluation:</b></p>
  <table>
  <thead>
    <tr>
      <th>Material</th>
      <th>Cross Section Area (m<sup>2</sup>)</th>
      <th>Limiting Constraint</th>
      <th>Total Weight (N)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Steel</td>
      <td>8.49 x 10<sup>-4</sup></td>
      <td>BD, BF Buckling</td>
      <td>5690</td>
    </tr>
    <tr>
      <td>Aluminum</td>
      <td>1.40 x 10<sup>-3</sup></td>
      <td>BD, BF Buckling</td>
      <td>3235</td>
    </tr>
    <tr>
      <td>Timber</td>
      <td>1.50 x 10<sup>-2</sup></td>
      <td>Deflection</td>
      <td>6012</td>
    </tr>
  </tbody>
  </table>
  
  <br><br><p><b>8). Final Design Presentation</b></p>
  <p>We choose the material resulting in the least total weight, aluminum. This design minimizes total weight, so stability could be improved by increasing the thickness of the members or adding more members.
    Also, since buckling in beams BD and BF governs the minimum cross section area, other beams could potentially be resized to further optimize weight. </p>
  <img src="{{ page.image9 | relative_url }}" alt="{{ page.imagealt9 }}">
  <br><br><p><b>Final design total weights of two trusses: 3235 N</b></p>
  <p><b>Total mass of two trusses: 330 kg</b></p>-->