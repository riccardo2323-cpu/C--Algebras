# Yang–Mills flow on the noncommutative two-torus and its finite approximations

## Research manuscript — scope and verification status

This note collects the proposed proof of two results in one place:

1. global smooth existence and uniqueness of the pure Yang–Mills gradient flow on a fixed smooth projective module over an irrational noncommutative two-torus; and
2. convergence, modulo gauge and on every bounded time interval, of the finite flows of Part IX to that smooth flow, without assuming that the finite initial energies are small or converge to the limiting initial energy.

**Status.** The calculations below give a proof candidate, not an independently certified theorem. In particular, the Sobolev tame estimates, the continuation argument through the DeTurck gauge, the finite Hodge estimate, and the compatibility of the weighted frame approximations with the gradient must be checked against the exact current book and audited independently before this text is incorporated. No claim is made for nonsmooth initial data, or for arbitrary finite sequences with no specified strong initial limit. No claim of bibliographic novelty is made.

The source of the book definitions used here is the local Part IX snapshot `parte9-nuova-3236422.tex` (commit `3236422`); its frame and Fourier estimates are treated as assumptions, not re-certified. The finite gauge argument also uses the finite Sobolev and Hodge ideas in `COMPATTEZZA_GAUGE_H1_PARTE_IX.md` (commit `ff56ec6ce7fa9a6c1b71dbe1a02e4801babaaf6c`); here the specific estimates needed for the comparison are restated and proved, subject to the stated frame assumptions.

### External context

Song and Wang, *Heat flow of Yang–Mills–Higgs functionals in dimension two*, [arXiv:1608.05463](https://arxiv.org/abs/1608.05463), §§3–4, use a DeTurck gauge and a curvature evolution equation on a classical surface. Their theorem does not establish the noncommutative or finite-dimensional statements below. Serfaty, *Gamma-convergence of gradient flows on Hilbert and metric spaces and applications*, [DOI 10.3934/dcds.2011.31.1427](https://doi.org/10.3934/dcds.2011.31.1427), §2, explains why static Γ-convergence alone does not imply convergence of flows. The comparison proof below takes a different, direct route and does not invoke her theorem. Sobolev theory on a fixed noncommutative torus is developed by Spera, *Sobolev theory for non commutative tori*, [Numdam](https://www.numdam.org/item/RSMUP_1991__86__143_0/), and by Xiong–Xu–Yin, [arXiv:1507.01789](https://arxiv.org/abs/1507.01789). The precise fixed-torus estimates used below are stated explicitly.

## 1. Continuous and finite data

Let `θ∈(0,1)\Q`, and let `A_θ^∞` be the smooth noncommutative torus with canonical trace `τ_θ` and commuting *-derivations `δ₁,δ₂`. Fix a smooth projection `Π∈M_b(A_θ^∞)`, and put

\[
 \mathcal B^\infty=\Pi M_b(A_\theta^\infty)\Pi,
 \qquad \tau=\operatorname{Tr}_b\otimes\tau_\theta.
\]

The unit of the corner is `Π`. On its smooth elements set

\[
 D_i^0x=\Pi\delta_i(x)\Pi.
\]

Each `D_i^0` is a trace-preserving *-derivation. A Hermitian connection in the fixed frame is written

\[
 \nabla_i=\Pi\delta_i+a_i,\qquad a_i\in\mathcal B^\infty,\quad a_i^*=-a_i.
\]

Its curvature and induced endomorphism derivations are

\[
 F=[\nabla_1,\nabla_2]=iC,\quad C=C^*,\qquad
 D_i=D_i^0+\operatorname{ad}(a_i).
\]

Thus `D_i` is a trace-preserving *-derivation and

\[
 [D_1,D_2]x=[F,x]=i[C,x].                                    \tag{1.1}
\]

For the energy `YM(a)=||F||²₂` and the real tracial `L²` metric, the negative gradient equation is

\[
 \dot a_1=-2D_2F=-2iD_2C,\qquad
 \dot a_2= 2D_1F= 2iD_1C.                                    \tag{1.2}
\]

The factor `2` fixes the time normalization throughout. The curvature obeys

\[
 \dot C=2(D_1^2+D_2^2)C.                                     \tag{1.3}
\]

Indeed `Ḟ=D₁ȧ₂−D₂ȧ₁`; this identity holds for smooth coefficients on the projective module.

For the finite models take coprime `p_j,q_j>0` with `p_j/q_j→θ`, `q_j→∞`,

\[
 K_j=p_jq_j,\quad L_j=q_j^2,\quad
 h_{1,j}=2\pi/K_j,\quad h_{2,j}=2\pi/L_j,\quad H_j=h_{1,j}h_{2,j}.
\]

Let `B_j`, its trace `τ_j`, its two commuting translations `α_{i,j}`, and the frame projection `e_j∈M_b(B_j)` be those of Part IX. The following frame properties are assumed:

- the ordered Fourier arrays of `e_j` and their fixed-order differences converge to those of `Π` in every fixed weighted `ℓ¹` norm;
- the polar transports `w_{i,j}` are ambient unitaries satisfying `w_{i,j}α_i(e_j)w_{i,j}*=e_j`, with `(w_{i,j}−1)/h_i` and its fixed-order differences uniformly controlled in the same weighted norms;
- products and adjoints converge on fixed Fourier windows, with tails controlled by the weighted `ℓ¹` norms; `I_j` denotes extension of centered finite Fourier coefficients by zero;
- `||x||∞≤N_j||x||₂,j` with `N_j=√(p_jq_j²)`, and `η_j=N_j max_i h_{i,j}→0`.

These are the finite-model interfaces that must be checked in the current book. We suppress `j` when no confusion can arise. The finite link fields satisfy

\[
 u_i\in eM_b(B_j)\alpha_i(e),\qquad u_iu_i^*=e,\quad u_i^*u_i=\alpha_i(e).
\]

Set

\[
 P(u)=u_1\alpha_1(u_2)\alpha_2(u_1^*)u_2^*,\quad
 Q(u)=\frac{P(u)-e}{H},\quad S(u)=\frac{Q(u)-Q(u)^*}{2},\quad
 \operatorname{YM}_j(u)=\|Q(u)\|_{2,j}^2.
\]

For `X_i*=-X_i` in the corner, a tangent vector is `δu_i=h_iX_i u_i`; its squared norm is `Σ_i||X_i||²₂,j`. Gauge acts by

\[
 u_i\mapsto vu_i\alpha_i(v^*),\qquad v\in U(eM_b(B_j)e).
\]

The energy and metric are gauge invariant. On the compact finite-dimensional link manifold the smooth negative-gradient flow exists for all time and satisfies

\[
 \operatorname{YM}_j(u_j(t))+
 \int_0^t\|\dot u_j(s)\|_j^2ds
 =\operatorname{YM}_j(u_j(0)).                                  \tag{1.4}
\]

## 2. Continuous a priori estimates

The estimates in this section apply to any smooth solution on its interval of existence. They impose no smallness condition on the energy.

### 2.1. Maximum principle for curvature

For every integer `n≥1`, traciality and integration by parts yield

\[
 \frac d{dt}\tau(C^{2n})
 =-4n\sum_i\tau\bigl(D_i(C^{2n-1})D_iC\bigr)\le0.            \tag{2.1}
\]

The nonnegativity in (2.1) does not use commutativity of `C` and `D_iC`. For `X=D_iC=X*`, the spectral resolution of `C` gives

\[
 \tau(D_i(C^{2n-1})X)=
 \iint\frac{\lambda^{2n-1}-\mu^{2n-1}}{\lambda-\mu}
 \,\tau(E_C(d\lambda)X E_C(d\mu)X)\ge0.
\]

The kernel is nonnegative, with its derivative value on the diagonal, and the measure is positive: for spectral projections `P,Q`, `τ(PXQX)=||QXP||²₂`. For smooth data all displayed operations are well-defined. Taking `n→∞`, using faithfulness and finiteness of `τ`, gives

\[
 \boxed{\|C(t)\|_\infty\le\|C(0)\|_\infty=:M.}             \tag{2.2}
\]

### 2.2. First and second covariant derivatives

Put

\[
 J_i=D_iC,\quad K_{ij}=D_iJ_j,\quad L_{kij}=D_kK_{ij},
\quad J^2=\sum_i\|J_i\|_2^2,\quad
 K^2=\sum_{i,j}\|K_{ij}\|_2^2,\quad
 L^2=\sum_{k,i,j}\|L_{kij}\|_2^2.
\]

The `J_i` are self-adjoint, and `K₁₂=K₂₁` because `[D₁,D₂]C=i[C,C]=0`. Differentiating `J_i=D_iC`, using (1.1)–(1.3), gives

\[
 \dot J_1=2\sum_lD_l^2J_1+4i[C,J_2],\quad
 \dot J_2=2\sum_lD_l^2J_2-4i[C,J_1].                         \tag{2.3}
\]

For example, `[D₁,D₂²]C=i[C,J₂]`, and the equal additional commutator comes from `[ȧ₁,C]`. Taking real tracial inner products with `J_i` gives

\[
 \frac d{dt}J^2+4K^2\le c_1 M J^2.                            \tag{2.4}
\]

The next estimate is intrinsic to the trace and derivation:

\[
 \boxed{\|J_i\|_4^2\le3M\|D_iJ_i\|_2.}                       \tag{2.5}
\]

Indeed `τ(J_i⁴)=−τ(C D_i(J_i³))`. Leibniz gives three terms, each bounded by `M||J_i||₄²||D_iJ_i||₂` by noncommutative Hölder. Division gives (2.5), with the zero case immediate.

Let `ε₁₂=1`, `ε₂₁=−1`, `ε₁₁=ε₂₂=0`. A further differentiation yields the exact identity

\[
 \dot K_{ij}=2\sum_lD_l^2K_{ij}
 +4i\sum_l\left(\epsilon_{il}[C,K_{lj}]
 +\epsilon_{jl}[C,K_{il}]+\epsilon_{jl}[J_i,J_l]\right).       \tag{2.6}
\]

To check the cancellation, `[D_i,D_l²]J_j=2iε_il[C,D_lJ_j]+iε_il[J_l,J_j]`; after multiplication by `2`, the last term cancels `[ȧ_i,J_j]=−2iΣ_lε_il[J_l,J_j]`. The remaining two terms arise by differentiating `[C,J_l]` in (2.3).

Since `||[C,K]||₂≤2M||K||₂` and, by (2.5),

\[
 \|[J_i,J_l]\|_2\le2\|J_i\|_4\|J_l\|_4\le cM K,
\]

integration by parts gives

\[
 \frac d{dt}K^2+4L^2\le c_2 M K^2.                            \tag{2.7}
\]

For every finite `T` in the smooth existence interval, Grönwall yields

\[
 \sup_{t\le T}(J(t)^2+K(t)^2)+\int_0^T(K(t)^2+L(t)^2)dt
 \le C_T(C(0),J(0),K(0)).                                     \tag{2.8}
\]

In particular the `L⁴` norms of `J_i` are uniformly bounded on `[0,T]` by (2.5).

### 2.3. An `H²` bound for the connection

Let `A_s(t)` denote the order-`s` Sobolev norm, `s=0,1,2`, of the pair `a(t)`, computed with the fixed smooth connection `D⁰`. These norms are equivalent to the corresponding ambient Fourier Sobolev norms: inserting `Π` into derivatives produces only multiplication by fixed smooth coefficients. We use

\[
 \|x\|_4\le c\|x\|_{H^1},\qquad
 \|x\|_\infty\le c\|x\|_{H^2}.                               \tag{2.9}
\]

For the second inequality, apply Cauchy–Schwarz to Fourier coefficients and use `Σ_{k∈Z²}(1+|k|²)^{-2}<∞`; the first follows by the Fourier convolution/Young estimate used in §4.1 below.

Equation (1.2) and (2.8) imply `A₀(t)≤C_T`. Since `D_l^0J_i=D_lJ_i−[a_l,J_i]`,

\[
 \frac d{dt}A_1(t)
 \le c\{K(t)+\|a(t)\|_4\sum_i\|J_i(t)\|_4\}
 \le C_T(1+A_1(t)).                                            \tag{2.10}
\]

For derivatives of a norm, apply the estimate first to `(A_s²+ε²)^{1/2}` and let `ε↓0`. Grönwall bounds `A₁` on finite intervals.

Expanding twice `D_i^0=D_i−ad(a_i)` expresses `(D⁰)²J` as a finite sum of terms with the orders of factors retained:

\[
 D^2J,\qquad a\,DJ,\qquad (D^0a)J,\qquad a^2J.
\]

By (2.9), Hölder, and the already established bounds on `A₁`, `K`, and `||J_i||₄`,

\[
 \|(D^0)^2J\|_2\le cL+C_T(1+A_2).
\]

Applying this to (1.2) yields

\[
 \frac d{dt}A_2(t)\le cL(t)+C_T(1+A_2(t)).                    \tag{2.11}
\]

Since `L∈L²(0,T)` by (2.8), Grönwall implies

\[
 \boxed{\sup_{0\le t<T}\|a(t)\|_{H^2}\le C_T}               \tag{2.12}
\]

for every finite `T` within the smooth existence interval. Constants may depend on the fixed frame, `T`, and the smooth initial norms; they do not depend on a small-energy hypothesis.

## 3. Local DeTurck construction and the remaining continuation interface

For completeness we spell out the continuation mechanism needed to turn (2.12) into global smooth existence. Put `div₀ a=Σ_iD_i^0a_i` and consider the modified equation

\[
 \dot a_i=\operatorname{YMFlow}_i(a)+2D_i(\operatorname{div}_0a). \tag{3.1}
\]

The added term is tangent to the gauge orbit. The second-order linear part is `2Σ_i(D_i^0)²` on each component; the commutator of the two fixed covariant derivatives produces only smooth lower-order coefficients. The other terms consist of fixed smooth coefficients and ordered products of the forms `a D⁰a` and `a³`.

For `s≥2`, the required tame estimate is

\[
 \|N(a)\|_{H^{s-1}}
 \le C_s(1+\|a\|_{H^2})^m(1+\|a\|_{H^s}),                  \tag{3.2}
\]

and `N:H²→H¹` is locally Lipschitz. For the quadratic term, an explicit Fourier proof is available. If `x_k,y_l` are the norms of the Fourier coefficients of `a,b`, respectively, split the convolution in the regions `|k|≥|l|` and `|l|>|k|`. The weight `(1+|k+l|)^{s-1}|l|` is bounded by a constant times `(1+|k|)^s` in the first region and by `(1+|l|)^s` in the second. Young's inequality and `||x||_{ℓ¹}≤C||a||_{H²}` give

\[
 \|a\,\delta_i b\|_{H^{s-1}}
 \le C_s(\|a\|_{H^s}\|b\|_{H^2}
          +\|a\|_{H^2}\|b\|_{H^s}).                         \tag{3.3}
\]

This estimate is unchanged by the twisting phases, whose absolute values are one. The cubic estimate follows from the same weighted convolution inequality. Smooth background coefficients give bounded lower-order terms.

To obtain a heat equation on a fixed ambient space, let `\mathsf P(x)=ΠxΠ` and define

\[
 L_{\rm diag}=\mathsf P\Delta\mathsf P+(1-\mathsf P)\Delta(1-\mathsf P),
 \qquad \Delta=\delta_1^2+\delta_2^2.
\]

`L_diag` preserves both ranges and differs from `Δ` by a first-order operator with smooth coefficients: the second-order coefficients in each off-diagonal term vanish because `\mathsf P(1-\mathsf P)=0`. The Fourier multiplier `e^{tΔ}` satisfies

\[
 \|e^{t\Delta}x\|_{H^{s+1}}\le C t^{-1/2}\|x\|_{H^s},\quad 0<t\le1. \tag{3.4}
\]

Treating the first-order difference and `N` in Duhamel's formula gives a contraction in `C([0,τ],H²)` on a ball of radius depending on `R=||a(0)||H²`, for a time `τ(R)>0`. The kernel `(t-s)^{-1/2}` is integrable. The diagonal operator and the nonlinear term preserve the corner, so the resulting solution stays in it.

For smooth initial data, (3.2), (3.4), and fractional Grönwall provide bounds of every `H^s` norm on that same interval; these bounds may depend on the initial `H^s` norm, but the interval depends only on `R`. With `γ=−2 div₀a`, solve the unitary corner ODE

\[
 \dot v=-v\gamma,\qquad v(0)=\Pi,
\]

and apply the gauge action `a_i↦va_iv*+vD_i^0(v*)`. Differentiation cancels the added gauge term and gives a smooth solution of (1.2). The group ODE is solved in each `H^s`, `s>1`, using the algebra property; the *-identity preserves unitarity.

Uniqueness for smooth solutions can be checked directly. If `z=a-b`, set `L=D_1^bz_2−D_2^bz_1`, `B=[z_1,z_2]`. Then `F_a−F_b=L+B`, and the negative-gradient equations give

\[
 \tfrac12\frac d{dt}\|z\|_2^2
 =-2\|L\|_2^2-2\operatorname{Re}\tau(B^*L)
   -4\operatorname{Re}\tau(F_a^*B).                            \tag{3.5}
\]

On an interval where the two solutions are smooth, `||B||₂≤C(||a||∞+||b||∞)||z||₂`; Young's inequality and Grönwall prove uniqueness.

**Audit boundary.** The above is a detailed construction of the needed continuation lemma, but it has not received an independent proof check. In particular, preservation of the corner in the mild formulation, the higher-order tame estimate at all integer orders, and the gauge ODE in the chosen Sobolev completions must be checked carefully. If they hold as stated, restarting from (2.12) at a putative finite maximal time gives global smooth existence and uniqueness. This implication does not extend automatically to `H¹` initial connections.

## 4. A finite comparison estimate at arbitrary bounded energy

### 4.1. Uniform Sobolev and Hodge estimates

For `x∈M_b(B_j)`, let `Δ_i=(α_i−1)/h_i`. The following finite estimate is uniform in `j`:

\[
 \|x\|_{4,j}^2\le C\|x\|_{2,j}
 \left(\|x\|_{2,j}+\left(\sum_i\|\Delta_i x\|_{2,j}^2\right)^{1/2}\right).
 \tag{4.1}
\]

To prove it, put `f(k)=||x̂(k)||_{HS}` on centered finite Fourier indices. Twisting only adds unit phases. Plancherel, coefficient convolution, and Young's inequality on the finite group give `||x||₄²≤||f||_{4/3}²`. Split the coefficients at radius `R≥1`. Hölder and the bounds on the number of lattice points and the tail of `Σ|k|^{-4}` yield

\[
 \|f\|_{4/3}\le C\{R^{1/2}\|f\|_2+R^{-1/2}\||k|f(k)\|_2\}.
\]

Choose `R=max(1,|||k|f||₂/||f||₂)` when `x≠0`. The centered representatives satisfy

\[
 \frac2\pi |k_i|\le\frac{|e^{ih_i k_i}-1|}{h_i}\le |k_i|,
\]

which proves (4.1). The constant does not depend on the dimension of `B_j`; the matrix frame size `b` is fixed.

Let `c=(c₁,c₂)` be admissible reference links, with unitary ambient extensions `C_i` and

\[
 c_i=C_i\alpha_i(e),\qquad
 \|C_i-1\|_\infty\le Bh_i,\qquad \|Q(c)\|_\infty\le B.      \tag{4.2}
\]

Set `β_i(x)=c_iα_i(x)c_i*` on the corner, `D_i=(β_i−1)/h_i` and `D_i†=(β_i^{-1}−1)/h_i`. Then

\[
 \|D_i x-\Delta_i x\|_{2,j}\le2B\|x\|_{2,j}.               \tag{4.3}
\]

Indeed `β_i x=C_iα_i(x)C_i*`, and each factor `C_i−1` contributes at most `Bh_i`.

For a pair `k=(k₁,k₂)` in the corner, let

\[
 Y^2=\sum_{i,l}\|D_l k_i\|_2^2,\quad
 \operatorname{curl}k=D_1k_2-D_2k_1,\quad
 \operatorname{div}k=\sum_iD_i^\dagger k_i.
\]

The covariant Hodge estimate is

\[
 Y^2\le\|\operatorname{curl}k\|_2^2+\|\operatorname{div}k\|_2^2
       +2B\sum_i\|k_i\|_2^2.                                 \tag{4.4}
\]

For the proof, `β₁β₂=Ad(P(c))β₂β₁`; hence
`||[D_1†,D_2]||_{2→2}≤2||P(c)−e||∞/(h₁h₂)≤2B`. Expanding the curl and divergence norms and using `||D_i†x||₂=||D_ix||₂` leaves only this mixed commutator. Cauchy–Schwarz gives (4.4). No commutativity of the covariant translations is assumed.

### 4.2. Exact finite first variation

For a field `u`, write `β_i^u(x)=u_iα_i(x)u_i*`, `D_i^u=(β_i^u−1)/h_i`, and `D_i^{u†}=((β_i^u)^{-1}−1)/h_i`. If `u_i(t)=e^{th_iX_i}u_i` with `X_i*=-X_i`, then

\[
 \dot P=h_1(X_1P-P\beta_2^uX_1)
             +h_2(\beta_1^uX_2P-PX_2).
\]

The support identities and traciality give

\[
 \left.\frac d{dt}\operatorname{YM}_j(u(t))\right|_{t=0}
 =2\operatorname{Re}\tau_j^{(b)}\!\left[
 S(u)^*\bigl(D_1^uX_2-D_2^uX_1\bigr)\right].                \tag{4.5}
\]

Thus the left-gradient components are `G₁(u)=−2D_2^{u†}S(u)`, `G₂(u)=2D_1^{u†}S(u)`.

### 4.3. Relative Coulomb gauge

For two fields `u,c`, minimize over finite gauge transformations

\[
 d_j([u],[c])^2=
 \min_v\sum_i h_i^{-2}\|vu_i\alpha_i(v^*)-c_i\|_2^2.
\]

The minimum exists. Replace `u` by a minimizer, let

\[
 g_i=u_i c_i^*=e+h_i z_i,\quad k_i=\operatorname{sk}(z_i),\quad
 x^2=\sum_i\|z_i\|_2^2,\quad
 H_k=\|D_1k_2-D_2k_1\|_2.
\]

The `g_i` are unitaries in the corner. For an infinitesimal gauge `v(t)=e^{tX}`, `X*=-X`, the reference-relative link transforms as `g_i↦v g_i β_i(v*)`. Differentiating the minimized functional, using `||g_i−e||₂²=2τ(e)−2Re τ(g_i)`, gives

\[
 \sum_iD_i^\dagger k_i=0.                                    \tag{4.6}
\]

Consequently (4.4) gives

\[
 \left(\sum_{i,l}\|D_lk_i\|_2^2\right)^{1/2}
 \le C_B(H_k+x).                                               \tag{4.7}
\]

Unitarity also gives the exact identity

\[
 z_i-k_i=-\tfrac12h_i z_i^*z_i.                              \tag{4.8}
\]

For `η_j x` sufficiently small, the twisted product rule, `||z_i||∞≤N_j x`, (4.3), and absorption imply

\[
 \sum_{i,l}\|D_lz_i\|_2\le C_B(H_k+x),\qquad
 \|z\|_4^2+\|k\|_4^2\le C_B x(H_k+x).                         \tag{4.9}
\]

Here the vector `L⁴` norms may be taken as any equivalent fixed finite sum of the component norms. In particular, the small quantity is `x`, the distance to the reference, not the energy of either field.

### 4.4. Relative gradient monotonicity

Define

\[
 Z=g_1\beta_1(g_2),\quad W=g_2\beta_2(g_1),\quad
 \mathcal D=Q(u)W-ZQ(c).
\]

`Z,W` are corner unitaries. Multiplication of the links gives `P(u)W=ZP(c)`, and hence the exact noncommutative identity

\[
 \mathcal D=D_1z_2-D_2z_1
 +z_1\beta_1(z_2)-z_2\beta_2(z_1).                             \tag{4.10}
\]

If `YM_j(u)≤E` and (4.2) holds, `||𝒟||₂≤C_{E,B}`. Also,

\[
 \|W-e\|_\infty\le C\eta_j x,\qquad
 \|W-e\|_2+\|Z-e\|_2\le C(\max_i h_i)x.
\]

Using (4.8)–(4.10), the product rule and (4.9),

\[
 \|S(u)-S(c)-\operatorname{curl}k\|_2
 \le C_{E,B}\{x(H_k+x)+(\eta_j+\max_i h_i)x\}.               \tag{4.11}
\]

For clarity, the potentially dangerous term is controlled using the energy rather than a pointwise bound on `Q(u)`:

\[
 \|\mathcal D(W^*-e)\|_2\le \|\mathcal D\|_2\|W-e\|_\infty
 \le C_{E,B}\eta_jx.
\]

The remaining background term is controlled by `||Q(c)||∞` and the `L²` bounds for `Z−e,W−e`.

Expanding `g_i=e+h_i z_i` without reordering factors gives

\[
 (D_i^u-D_i)k_l=
 z_i\beta_i(k_l)+\beta_i(k_l)z_i^*+h_i z_i\beta_i(k_l)z_i^*,
\]

and therefore, by (4.9),

\[
 \|(D_i^u-D_i)k_l\|_2\le C_Bx(H_k+x).                         \tag{4.12}
\]

The first variation (4.5) gives

\[
\begin{aligned}
 \sum_i\langle G_i(u)-G_i(c),k_i\rangle_{\mathbb R L^2}
 ={}&2\langle S(u)-S(c),\operatorname{curl}k\rangle\\
 &+2\langle S(u),(D_1^u-D_1)k_2-(D_2^u-D_2)k_1\rangle.
\end{aligned}                                                    \tag{4.13}
\]

By (4.11)–(4.12) and `||S(u)||₂≤√E`, its right side is at least

\[
 2H_k^2-C_{E,B}xH_k^2-C_{E,B}xH_k-C_{E,B}x^2.
\]

Choose `δ>0` and `j₀` so that `C_{E,B}δ≤1/2` and `η_jδ` is small. Young's inequality then proves

\[
 \boxed{\sum_i\langle G_i(u)-G_i(c),k_i\rangle
 \ge-C_{E,B}x^2,\quad x\le\delta,\ j\ge j_0.}                \tag{4.14}
\]

This estimate permits any fixed energy bound `E`; it is local only in the distance from the reference.

### 4.5. Stability of the flows

Let `u_j(t)` be a finite negative-gradient flow and let `c_j(t)` be any smooth admissible reference curve satisfying (4.2) uniformly. Define

\[
 Y_i^c=\frac{\dot c_i c_i^*}{h_i},\qquad
 \rho_j(t)^2=\sum_i\|Y_i^c+G_i(c)\|_2^2.
\]

Assume `YM_j(u_j(0))≤E`. By (1.4), this bound persists. Put `x_j(t)=d_j([u_j(t)],[c_j(t)])`. At a fixed time choose a minimizing gauge and keep it fixed when computing the upper right derivative; the new minimum at a nearby time is bounded by the value for that fixed gauge. The minimum is locally Lipschitz because the finite gauge group is compact and the underlying function is smooth.

For `u_i=g_i c_i`, `g_i=e+h_i z_i`, `k_i=sk(z_i)`, traciality and unitarity give

\[
 \tfrac12\frac d{dt}\sum_i\|z_i\|_2^2
 =-\sum_i\langle G_i(u)-G_i(c),k_i\rangle
   -\sum_i\langle Y_i^c+G_i(c),k_i\rangle.                    \tag{4.15}
\]

Consequently, as long as `x_j≤δ`,

\[
 \tfrac12\frac d{dt}x_j^2\le C_{E,B}x_j^2+\rho_jx_j
 \quad\text{for a.e. }t.
\]

Apply this inequality to `(x_j²+ε²)^{1/2}`, let `ε↓0`, and use Grönwall. If the initial distance and residual are small enough to prevent exit from the `δ`-ball, then

\[
 \boxed{x_j(t)\le e^{Ct}\left(x_j(0)+\int_0^t\rho_j(s)ds\right),
 \quad 0\le t\le T.}                                           \tag{4.16}
\]

The constants depend on `E,B,T` and the fixed frame, not on `j`. No differentiable choice of minimizing gauges is used.

## 5. Smooth reference recovery and convergence of finite flows

Let `a(t)` be a smooth solution of (1.2) on `[0,T]`, smooth jointly in time and in all Fourier orders. The latter is more than enough for the following uniform estimates. Define the finite reference links by the Part IX recovery construction:

\[
 b_{i,j}(t)=\operatorname{sk}\bigl(e_j\mathcal T_j(a_i(t))e_j\bigr),\quad
 c_{i,j}(t)=\exp_{e_j}(h_i b_{i,j}(t))w_{i,j}.
\]

Here `𝒯_j` is ordered Fourier periodization, not a homomorphism from the irrational torus. An ambient extension is

\[
 C_{i,j}(t)=(1-e_j+\exp_{e_j}(h_i b_{i,j}(t)))w_{i,j}
           =1+h_iT_{i,j}(t).
\]

The frame hypotheses and compactness of the image of the smooth curve in each required weighted Fourier space imply, uniformly for `t∈[0,T]`,

\[
 T_{i,j}\to T_i:=[\Pi,\delta_i\Pi]+a_i\quad\text{in }\ell^1_2,
 \qquad \Delta_kT_{i,j}\to\delta_kT_i\quad\text{in }\ell^1_1.
 \tag{5.1}
\]

The weighted convergence of the exponentials follows from their absolutely convergent power series and the twisted Leibniz rule; centered wrap can only decrease the Fourier weight. It also gives `||C_{i,j}−1||∞≤Bh_i` uniformly.

The exact projective identity

\[
 Q_j(c)=e_j\bigl[\Delta_1T_{2,j}-\Delta_2T_{1,j}
  +T_{1,j}\alpha_1(T_{2,j})-T_{2,j}\alpha_2(T_{1,j})\bigr]
 (C_{2,j}\alpha_2(C_{1,j}))^*e_j                              \tag{5.2}
\]

follows by expanding `C₁α₁(C₂)−C₂α₂(C₁)` and using
`C_iα_i(e)C_i*=e`. Inserting (5.1), and the Part IX block calculation for the curvature of `Π`, gives

\[
 Q_j(c)\to F(a)\quad\text{in }\ell^1_1,\quad
 \sup_{j,t}\|Q_j(c(t))\|_\infty<\infty.                     \tag{5.3}
\]

Thus the reference satisfies (4.2). The weighted convergence in (5.3), rather than just `ℓ¹` convergence of the curvatures, is needed below.

Let `S_j=sk(Q_j(c))` and `D_i^{c†}=((β_i^c)^{-1}−1)/h_i`. Since `C_i=1+h_iT_i` and the support relations allow `c_i*S_jc_i=C_i*S_jC_i`,

\[
 D_i^{c\dagger}S_j=-\Delta_i^-S_j+
 \alpha_i^{-1}\!\left(T_{i,j}^*S_j+S_jT_{i,j}
                         +h_iT_{i,j}^*S_jT_{i,j}\right).        \tag{5.4}
\]

The limits `T_i*=-T_i`, `S_j→F(a)` and `δ_iF+[[Π,δ_iΠ],F]=Πδ_i(F)Π` give

\[
 D_i^{c\dagger}S_j\to-D_i^aF(a)\quad\text{in }\ell^1
 \quad\text{uniformly on }[0,T].                                \tag{5.5}
\]

The identity for the corner derivative follows by differentiating `F=ΠFΠ`; it uses `Π(δ_iΠ)Π=0`.

Because `w_i,e_j` are independent of time, the derivative of the exponential yields

\[
 \frac{\dot c_{i,j}c_{i,j}^*}{h_i}
 =\int_0^1e_{e_j}^{s h_i b_{i,j}}\dot b_{i,j}
                e_{e_j}^{-s h_i b_{i,j}}ds
 \longrightarrow\dot a_i\quad\text{in }\ell^1                 \tag{5.6}
\]

uniformly in time. Combining (5.5)–(5.6) with (1.2) shows that the residual in (4.16) satisfies

\[
 \int_0^T\rho_j(t)dt\longrightarrow0.                         \tag{5.7}
\]

We have therefore reached the following conditional statement.

**Smooth-reference convergence statement.** Assume the finite frame interfaces of §1, the continuous smooth solution `a(t)` on `[0,T]`, and the finite estimates of §4. Let `u_j(t)` be any finite negative-gradient flows with

\[
 \sup_j\operatorname{YM}_j(u_j(0))<\infty,\qquad
 d_j([u_j(0)],[c_j(0)])\to0.
\]

Then

\[
 \boxed{\sup_{0\le t\le T}d_j([u_j(t)],[c_j(t)])\to0.}       \tag{5.8}
\]

Indeed, (5.7) and the initial convergence eventually make the right-hand side of (4.16) smaller than its admissible radius; the estimate then holds throughout `[0,T]`. Because the polar transports `w_i` are fixed in time, scaled link differences equal differences of polar-chart potentials. Consequently the minimizing gauges in (5.8), possibly chosen separately for each `t`, yield convergence to `a(t)` in coefficient `L²`, uniformly in time. No continuity of these gauges in time is asserted.

If the global smooth continuation construction of §3 is valid, `T` in (5.8) is arbitrary. This would give convergence on every compact time interval for every smooth continuous initial connection, every fixed projective class, and all finite initial sequences meeting the two displayed conditions. It would still not give uniform convergence on `[0,∞)` or a theorem for every weak initial connection.

## 6. Exact limitations and audit checklist

1. **Continuous continuation.** The curvature identities and bounds of §2 are derived for smooth solutions. The global conclusion still depends on a rigorous verification of the full local DeTurck construction in §3, particularly the corner-preserving mild equation, tame estimates at all orders, the gauge ODE and uniqueness.
2. **Finite comparison.** The proof of (4.14) must be independently checked, including the relative Coulomb stationarity equation, the covariant Hodge identity with both supports, the noncommutative product estimates, and the derivative of the gauge-orbit minimum. Numerical tests alone do not verify the constants.
3. **Changing algebras.** The limits (5.1)–(5.6) depend on the precise weighted frame and Fourier interfaces of the current Part VIII and IX. The proof cannot be certified merely from matching dimensions, traces or K-theory classes. The exact ordered cocycle, all supports, the background connection and the transverse differences must be checked against the actual frame construction.
4. **Weak initial data.** The constants in §2 depend on `||F(0)||∞` and on covariant derivatives of the initial curvature. They are not uniform for a general `H¹` initial potential. The argument does not prove a global weak-flow theory, compactness of all finite energy sublevels, or convergence for arbitrary energy-bounded initial sequences.
5. **Initial energy convergence.** The stability statement (5.8) does not assume convergence of initial energies. It concerns connection convergence, not uniform convergence of the energies up to time zero. In fact, high-frequency initial fields may have potentials converging strongly to zero while their energies tend to a positive number.
6. **Sources and priority.** Song–Wang treat the classical Yang–Mills–Higgs system on a surface. Sandier–Serfaty provide abstract criteria for convergence of gradient flows. Neither is asserted here to prove the noncommutative finite comparison. A complete literature comparison is required before claiming that any result in this note is new.
7. **Numerical checks.** Local scripts `test_19_identita_confronto.py`, `test_19_curvatura_riferimento.py`, `test_19_coulomb.py`, and `test_21_gerarchia_curvatura.py` check selected finite matrix identities and signs. They do not prove any dimension-uniform estimate, continuum limit, local existence theorem or uniqueness statement.

No book file is modified by this manuscript.

## 7. Complement: an exact finite curvature maximum principle

The following independent estimate holds for every finite flow once the real part of its initial plaquette is positive. It is not needed in §4–5 but records the discrete counterpart of §2.1.

Let `P` be the finite plaquette and set

\[
 C=\frac{P-P^*}{2iH},\qquad A=\frac{P+P^*}{2},\qquad
 B_i^\pm=(\beta_i^u)^{\pm1}(C).
\]

These are elements of the corner; `C,A` are self-adjoint, commute, and satisfy `A²+H²C²=e`. Substituting the finite negative-gradient equations into the exact variation of `P` gives

\[
 \dot C=2\sum_i h_i^{-2}
 \left[\tfrac12\{A,B_i^++B_i^-\}-2AC
 +\sigma_i\tfrac{iH}{2}\bigl([B_i^+,C]-[B_i^-,C]\bigr)\right],
 \quad \sigma_1=1,\quad\sigma_2=-1.                            \tag{7.1}
\]

If `A>0` and `v` lies in an extremal eigenspace of `C`, then `A` acts there as a positive scalar, the expectations of `[B_i^±,C]` vanish, and `B_i^±` lie between the same spectral endpoints as `C`. Thus the largest eigenvalue of `C` is nonincreasing and the smallest is nondecreasing. This applies also at multiplicities by the one-sided derivative formula for extremal eigenvalues.

If initially `A(0)>0`, then `H||C(0)||∞<1`. The endpoint monotonicity on the interval of positivity gives `||C(t)||∞≤||C(0)||∞`; hence

\[
 A(t)^2=e-H^2C(t)^2\ge(1-H^2\|C(0)\|_\infty^2)e>0.
\]

A first-exit argument and global existence of the finite ODE imply `A(t)>0` for all `t`. Consequently, for every real scalar `c`,

\[
 \|C(t)-ce\|_\infty\le\|C(0)-ce\|_\infty.                  \tag{7.2}
\]

If `YM_j(u_j(0))≤E`, then energy dissipation and the block estimate give

\[
 \|P_j(t)-e_j\|_\infty\le H_jN_j\sqrt E\to0
\]

uniformly in time. Thus the hypothesis of (7.2) is automatic for large `j` on any fixed energy sublevel, even when the energy is not close to the minimum. The estimate does not by itself provide a dimension-independent bound on `||C_j(0)||∞` from a mere `L²` energy bound.

There is also a tracial `L^p` contraction for `p≥2` if `H||C(0)||∞<1/√2`, again automatic for large `j` on a fixed energy sublevel. Put `g(s)=√(1−H²s²)f'(s)`. Tracing (7.1), using `A=√(e−H²C²)`, the functional calculus and trace invariance, gives

\[
 \frac d{dt}\tau(f(C))=-2\sum_i h_i^{-2}\tau\!\left[
   (g(\beta_i^uC)-g(C))(\beta_i^uC-C)\right].                  \tag{7.3}
\]

For `f(s)=|s|^p`, `p≥2`, the function `g` is increasing on `|Hs|≤1/√2`. The trace terms are nonnegative by the spectral-projection argument for two self-adjoint matrices: `τ(P_λQ_μ)≥0` and `(g(λ)−g(μ))(λ−μ)≥0`. Thus `||C(t)||_{p,j}≤||C(0)||_{p,j}`. This does not prove a uniform gain from an initial `L²` bound to an `L^p` bound.

The local script `test_20_maximum_curvatura.py` checks (7.1) and (7.3) for a non-invariant projective corner. It is a sign and formula check, not a proof of the theorem or its continuum consequences.
