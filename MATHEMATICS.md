# Mathematical Specification for the Tiling Visualizer

This document explains the mathematical construction implemented by the tiling visualizer, together with the auxiliary mathematics used by the interactive canvas.

The implementation specializes to perfect-square board dimensions $N=m^2$.

For the official $2025\times2025$ instance, $m=45$ and $N=45^2=2025$.

## 1. Main Parameters

The program defines $\boxed{N=m^2}$ where:

- $m$ is the construction parameter.
- $N$ is the side length of the square grid.

Hence the total number of unit squares on the board is $N^2=(m^2)^2=m^4$.

For $m=45$: $N=2025$ and $N^2=2025^2=4,100,625$.

# Part I (IMO Construction Mathematics)

Coordinates are 0-based with the origin at the top-left cell. Both column index $x$ and row index $y$ range over $\\{0, \ldots, N-1\\}$.

## 2. Number and Coordinates of the Uncovered Squares

The construction creates one uncovered square for every pair $0\le i,j<m$.

The hole corresponding to $(i,j)$ is placed at $\boxed{x=im+j}$ and $\boxed{y=jm+(m-1-i)}$.

Thus there are exactly $m\cdot m=m^2=N$ holes.

For $m=45$: $\boxed{2025\text{ holes}}$.

### Why every column gets exactly one hole

Every integer in $\\{0,1,\ldots,m^2-1\\}$ has a unique quotient-remainder representation $x=im+j$, with $0\le i,j<m$.

Therefore every column contains exactly one hole.

### Why every row gets exactly one hole

Rewrite the y-coordinate as $y=jm+r$, where $r=m-1-i$.

Since $0\le i<m$, we also have $0\le r<m$.

Again, every row index has a unique quotient-remainder representation. Hence every row contains exactly one hole.

Therefore the construction satisfies $\boxed{\text{exactly one uncovered square in every row and column}}$.

## 3. Central Square Tiles

The central part contains $\boxed{(m-1)^2}$ square tiles.

There are $m-1$ choices for one index and independently $m-1$ choices for the other, giving $(m-1)(m-1)=(m-1)^2$.

For $m=45$: $44^2=\boxed{1936\text{ central tiles}}$.

Each central tile has dimensions $\boxed{m\times m}$ and therefore area $\boxed{m^2}$.

The starting coordinates used by the construction are $\boxed{x=um+v+1}$ and $\boxed{y=vm+(m-1-u)}$ for $0\le u,v<m-1$.

## 4. Total Area of the Central Tiles

Number of central tiles: $(m-1)^2$.

Area of each central tile: $m^2$.

Therefore $\boxed{A_c=(m-1)^2m^2}$.

For $m=45$: $A_c=44^2\cdot45^2 = 1936\cdot2025 = \boxed{3,920,400}$.

## 5. Boundary Wing Tiles

There are four families of boundary tiles:

- Top wings
- Bottom wings
- Left wings
- Right wings

Each family contains $m-1$ tiles.

Hence the total number of boundary tiles is $\boxed{4(m-1)}$.

For $m=45$: $4(44)=\boxed{176\text{ wing tiles}}$.

## 6. Top and Bottom Wing Dimensions

Top wings at $x=(k-1)m, y=0$; Bottom wings at $x=m^2-km, y=m^2-m+k$ for $k \in \\{1, \ldots, m-1\\}$

For $k=1,2,\ldots,m-1$, the top and bottom wings have dimensions $\boxed{m\times(m-k)}$.

Their individual area is therefore $A_k=m(m-k)$.

## 7. Left and Right Wing Dimensions

Left wings at $x=0, y=km$; Right wings at $x=m^2-k, y=m^2-(k+1)m$ for $k \in \\{1, \ldots, m-1\\}$

For the same values of $k$, the left and right wings have dimensions $\boxed{k\times m}$.

Their individual area is $A_k=km$.

## 8. Area of One Complete Wing Family

For one direction, the total area is $\sum_{k=1}^{m-1}m(m-k)$.

Factor out $m$: $m\sum_{k=1}^{m-1}(m-k)$.

As $k$ runs from $1$ to $m-1$, the values $m-k$ are $m-1,m-2,\ldots,1$.

Therefore $\sum_{k=1}^{m-1}(m-k) = 1+2+\cdots+(m-1)$.

Using $1+2+\cdots+n=\frac{n(n+1)}2$, with $n=m-1$, we obtain $1+2+\cdots+(m-1) = \frac{m(m-1)}2$.

Thus one wing family has total area $\boxed{A_{\text{one wing}}=\frac{m^2(m-1)}2}$.

For $m=45$: $\frac{45^2\cdot44}{2} = \boxed{44,550}$.

## 9. Area of All Four Wing Families

There are four identical total-area contributions: $4\cdot\frac{m^2(m-1)}2$.

Therefore $\boxed{A_w=2m^2(m-1)}$.

For $m=45$: $A_w=2\cdot45^2\cdot44 = \boxed{178,200}$.

## 10. Number of Total Tiles

The central tiles contribute $(m-1)^2$ and the boundary wings contribute $4(m-1)$.

Therefore $T=(m-1)^2+4(m-1)$.

Factor: $T=(m-1)(m+3)$.

Expanding gives $\boxed{T=m^2+2m-3}$.

For $m=45$: $T=45^2+2(45)-3 = 2025+90-3 = \boxed{2112}$.

So the construction displayed by the visualizer uses $\boxed{2112\text{ rectangular tiles}}$.

## 11. Uncovered Area

Each uncovered hole is a $1\times1$ unit square.

There are $m^2$ holes, so the total uncovered area is $\boxed{A_h=m^2}$.

Since $N=m^2$, this can also be written as $\boxed{A_h=N}$.

For the official case: $\boxed{A_h=2025}$.

## 12. Total Board Area

The board is $N\times N$, so $\boxed{A_{\text{grid}}=N^2}$.

Since $N=m^2$, $\boxed{A_{\text{grid}}=m^4}$.

For $m=45$: $A_{\text{grid}}=2025^2 = \boxed{4,100,625}$.

## 13. Construction Summary for $N=2025$

| Quantity               |            Formula |       Value |
| ---------------------- | -----------------: | ----------: |
| Construction parameter |                $m$ |        $45$ |
| Grid side              |            $N=m^2$ |      $2025$ |
| Total unit squares     |          $N^2=m^4$ | $4,100,625$ |
| Uncovered squares      |              $m^2$ |     $2,025$ |
| Central tiles          |          $(m-1)^2$ |     $1,936$ |
| Wing tiles             |           $4(m-1)$ |       $176$ |
| Total tiles            |         $m^2+2m-3$ |     $2,112$ |
| Central covered area   |       $m^2(m-1)^2$ | $3,920,400$ |
| One wing-family area   | $\frac{m^2(m-1)}2$ |    $44,550$ |
| All wing area          |        $2m^2(m-1)$ |   $178,200$ |
| Uncovered area         |              $m^2$ |     $2,025$ |
| Total area             |              $m^4$ | $4,100,625$ |

# Part II (Programmatic Row/Column Verification)

## 14. Row and Column Hole Counting

The visualizer verifies the construction by maintaining two counting arrays: $R_0,R_1,\ldots,R_{N-1}$ for row counts and $C_0,C_1,\ldots,C_{N-1}$ for column counts.

For every hole at $(x,y)$, the program performs $C_x\leftarrow C_x+1$ and $R_y\leftarrow R_y+1$.

The construction is accepted exactly when $\boxed{R_i=1 \text{ and } C_i=1\quad\forall i\in\\{0,\ldots,N-1\\}}$.

Thus, the verification confirms that the generated hole list contains exactly one hole in every row and every column.

### Scope of the Verification

This routine does **not** independently verify:

- Tile dimensions
- Tile positions
- Tile-to-tile overlap
- Whether tiles cover all non-hole cells
- Whether every tile lies within the board
- Whether the generated tiling is optimal

The construction code is intended to generate those properties.

## 15. Tile Area Formula Used by the Inspector

For any rectangular tile of width $w$ and height $h$, the area is $\boxed{A=wh}$.

The cell inspector uses this formula to display the area of the tile containing the hovered unit square.

# Part III (Canvas and Coordinate Mathematics)

The following formulas are implementation mathematics for rendering the construction. They are not part of the IMO combinatorial construction itself.

## 16. Grid Coordinate from Screen Coordinate

Given a position $(s_x,s_y)$ relative to the top-left corner of the canvas (in CSS pixels), the corresponding grid coordinate is $\boxed{x=\left\lfloor\frac{s_x-\text{offsetX}}{\text{scale}}\right\rfloor}$ and $\boxed{y=\left\lfloor\frac{s_y-\text{offsetY}}{\text{scale}}\right\rfloor}$.

The floor operation identifies the unit square containing the cursor.

## 17. Grid-to-Screen Transformation

Rendering applies the inverse affine transformation: $\boxed{s_x=\text{offsetX}+x\cdot\text{scale}}$ and $\boxed{s_y=\text{offsetY}+y\cdot\text{scale}}$.

Thus one grid unit is represented by `scale` screen units.

## 18. Fit-to-Screen Scaling

Let the canvas dimensions be $W\times H$, with padding $P=40$.

The usable dimensions are $W_a=W-2P$ and $H_a=H-2P$.

The board must fit in both directions, so the scale is chosen as $\boxed{\text{scale}=\min\left(\frac{W_a}{N},\frac{H_a}{N}\right)}$.

## 19. Centering the Board

After choosing the scale, the board is centered by setting $\boxed{\text{offsetX}=\frac{W-N\cdot\text{scale}}2}$ and $\boxed{\text{offsetY}=\frac{H-N\cdot\text{scale}}2}$.

## 20. Mouse-Wheel Zoom

The visualizer uses multiplicative zoom factors: $z = 1.15$ for $\Delta y<0$, and $z = 0.85$ for $\Delta y\ge0$.

The new scale is $\boxed{\text{newScale}=\text{scale}\cdot z}$.

The resulting scale is constrained to $\boxed{0.01\le\text{scale}\le200}$.

To keep the point under the mouse stationary during zooming, the offsets are updated by $\boxed{\text{offsetX}'=x_m-(x_m-\text{offsetX})\frac{\text{newScale}}{\text{scale}}}$ and $\boxed{\text{offsetY}'=y_m-(y_m-\text{offsetY})\frac{\text{newScale}}{\text{scale}}}$.

## 21. Hole Search and Centering

When a hole with grid coordinate $(x_h,y_h)$ is selected, the visualizer chooses $\boxed{\text{scale}=\max\left(8,\frac{W}{2m}\right)}$ where $W$ is the viewport width.

A unit square from $(x_h,y_h)$ to $(x_h+1,y_h+1)$ has center $\boxed{(x_h+0.5,y_h+0.5)}$.

Therefore the camera is centered using $\boxed{\text{offsetX}=\frac{W}{2}-(x_h+0.5)\cdot\text{scale}}$ and $\boxed{\text{offsetY}=\frac{H}{2}-(y_h+0.5)\cdot\text{scale}}$.

## 22. Verification Scanner

The visual verification animation scans from coordinate $0$ to $N$.

Its per-frame increment is $\boxed{\text{scanSpeed}=\max\left(1,\frac{N}{60}\right)}$.

At every animation frame, $\boxed{\text{verifyProgress}\leftarrow\text{verifyProgress}+\text{scanSpeed}}$.

The mathematical verification starts once $\text{verifyProgress}\ge N$.
