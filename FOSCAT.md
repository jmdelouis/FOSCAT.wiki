# FOSCAT Library - Class Documentation

## CircSpline.py
Class: CircSpline
No description available.
Method: __init__
Initialize the circular spline with the given number of nodes and degree.
Method: _compute_norm
Compute normalization factor for the ith element.
Method: yplus
Compute yplus value for a given x based on the spline's degree.
Method: calculate
Calculate circular spline values for a given x.


## FoCUS.py
Class: FoCUS
No description available.
Method: __init__
No description available.
Method: get_type
No description available.
Method: get_mpi_type
No description available.
Method: conv_to_FoCUS
No description available.
Method: diffang
No description available.
Method: corr_idx_wXX
No description available.
Method: get_rank
No description available.
Method: get_size
No description available.
Method: barrier
No description available.
Method: toring
No description available.
Method: ud_grade
No description available.
Method: ud_grade_2
No description available.
Method: up_grade
No description available.
Method: fill_1d
No description available.
Method: fill_2d
No description available.
Method: fill_healpy
No description available.
Method: ud_grade_1d
No description available.
Method: up_grade_2_1d
No description available.
Method: convol_1d
No description available.
Method: smooth_1d
No description available.
Method: up_grade_1d
No description available.
Method: init_index
No description available.
Method: auto_cross_2
No description available.
Method: auto_cross_2
No description available.
Method: swapaxes
No description available.
Method: masked_mean
No description available.
Method: reduce_dim
No description available.
Method: conv2d
No description available.
Method: convol
No description available.
Method: smooth
No description available.
Method: get_kernel_size
No description available.
Method: get_nb_orient
No description available.
Method: get_ww
No description available.
Method: plot_ww
No description available.


## GetGPUinfo.py
No classes found or file does not contain class definitions.


## Spline1D.py
Class: Spline1D
No description available.
Method: __init__
No description available.
Method: _fact_spline
No description available.
Method: yplus_spline1d
No description available.
Method: calc_spline1d
No description available.


## Synthesis.py
Class: Loss
No description available.
Method: __init__
No description available.
Method: eval
No description available.
Class: Synthesis
No description available.
Method: __init__
No description available.
Method: get_gpu
No description available.
Method: stop_synthesis
No description available.
Method: check_dense
No description available.
Method: loss
No description available.
Method: getgpumem
No description available.
Method: info_back
No description available.
Method: calc_grad
No description available.
Method: xtractmap
No description available.
Method: run
No description available.
Method: get_history
No description available.


## backend.py
Class: foscat_backend
No description available.
Method: __init__
No description available.
Method: bk_SparseTensor
No description available.
Method: bk_sparse_dense_matmul
No description available.
Method: conv2d
No description available.
Method: bk_threshold
No description available.
Method: bk_maximum
No description available.
Method: bk_device
No description available.
Method: bk_ones
No description available.
Method: bk_conv1d
No description available.
Method: bk_flattenR
No description available.
Method: bk_flatten
No description available.
Method: bk_resize_image
No description available.
Method: bk_L1
No description available.
Method: bk_reduce_sum
No description available.
Method: constant
No description available.
Method: bk_reduce_mean
No description available.
Method: bk_reduce_std
No description available.
Method: bk_sqrt
No description available.
Method: bk_abs
No description available.
Method: bk_is_complex
No description available.
Method: bk_norm
No description available.
Method: bk_square
No description available.
Method: bk_log
No description available.
Method: bk_matmul
No description available.
Method: bk_tensor
No description available.
Method: bk_complex
No description available.
Method: bk_gather
No description available.
Method: bk_exp
No description available.
Method: bk_min
No description available.
Method: bk_argmin
No description available.
Method: bk_tanh
No description available.
Method: bk_max
No description available.
Method: bk_argmax
No description available.
Method: bk_reshape
No description available.
Method: bk_repeat
No description available.
Method: bk_tile
No description available.
Method: bk_roll
No description available.
Method: bk_expand_dims
No description available.
Method: bk_transpose
No description available.
Method: bk_concat
No description available.
Method: bk_conjugate
No description available.
Method: bk_real
No description available.
Method: bk_imag
No description available.
Method: bk_relu
No description available.
Method: bk_cast
No description available.


## scat.py
Class: scat
No description available.
Method: __init__
No description available.
Method: set_bk_type
No description available.
Method: get_j_idx
No description available.
Method: get_S0
No description available.
Method: get_S1
No description available.
Method: get_S2
No description available.
Method: get_S2L
No description available.
Method: get_P00
No description available.
Method: reset_P00
No description available.
Method: constant
No description available.
Method: domult
No description available.
Method: dodiv
No description available.
Method: domin
No description available.
Method: doadd
No description available.
Method: relu
No description available.
Method: __add__
No description available.
Method: toreal
No description available.
Method: addcomplex
No description available.
Method: add_complex
No description available.
Method: real
No description available.
Method: __radd__
No description available.
Method: __truediv__
No description available.
Method: __rtruediv__
No description available.
Method: __sub__
No description available.
Method: __rsub__
No description available.
Method: __mul__
No description available.
Method: relu
No description available.
Method: __rmul__
No description available.
Method: l1_abs
No description available.
Method: plot
No description available.
Method: save
No description available.
Method: read
No description available.
Method: get_np
No description available.
Method: std
No description available.
Method: mean
No description available.
Method: iso_mean
No description available.
Method: iso_std
No description available.
Method: cleanval
No description available.
Method: filter_inf
No description available.
Method: interp
No description available.
Method: flatten
No description available.
Method: flattenMask
No description available.
Method: model
No description available.
Method: findn
No description available.
Method: findidx
No description available.
Method: extrapol_s2
No description available.
Method: extrapol_s1
No description available.
Method: extrapol
No description available.
Class: funct
No description available.
Method: fill
No description available.
Method: moments
No description available.
Method: eval
No description available.
Method: square
No description available.
Method: sqrt
No description available.
Method: reduce_mean
No description available.
Method: reduce_sum
No description available.
Method: ldiff
No description available.
Method: log
No description available.
Method: abs
No description available.
Method: inv
No description available.
Method: one
No description available.
Method: eval_comp_fast
No description available.
Method: eval_fast
No description available.


## scat1D.py
Class: scat1D
No description available.
Method: __init__
No description available.
Method: get_j_idx
No description available.
Method: get_S0
No description available.
Method: get_S1
No description available.
Method: get_S2
No description available.
Method: get_S2L
No description available.
Method: get_P00
No description available.
Method: reset_P00
No description available.
Method: constant
No description available.
Method: domult
No description available.
Method: dodiv
No description available.
Method: domin
No description available.
Method: doadd
No description available.
Method: relu
No description available.
Method: __add__
No description available.
Method: toreal
No description available.
Method: addcomplex
No description available.
Method: add_complex
No description available.
Method: real
No description available.
Method: __radd__
No description available.
Method: __truediv__
No description available.
Method: __rtruediv__
No description available.
Method: __sub__
No description available.
Method: __rsub__
No description available.
Method: __mul__
No description available.
Method: relu
No description available.
Method: __rmul__
No description available.
Method: l1_abs
No description available.
Method: plot
No description available.
Method: save
No description available.
Method: read
No description available.
Method: get_np
No description available.
Method: std
No description available.
Method: mean
No description available.
Method: iso_mean
No description available.
Method: iso_std
No description available.
Method: cleanval
No description available.
Method: filter_inf
No description available.
Method: interp
No description available.
Method: model
No description available.
Method: findn
No description available.
Method: findidx
No description available.
Method: extrapol_s2
No description available.
Method: extrapol_s1
No description available.
Method: extrapol
No description available.
Class: funct
No description available.
Method: fill
No description available.
Method: ud_grade
No description available.
Method: up_grade
No description available.
Method: smooth
No description available.
Method: convol
No description available.
Method: eval
No description available.
Method: square
No description available.
Method: sqrt
No description available.
Method: reduce_mean
No description available.
Method: reduce_sum
No description available.
Method: ldiff
No description available.
Method: log
No description available.
Method: abs
No description available.
Method: inv
No description available.
Method: one
No description available.
Method: eval_comp_fast
No description available.
Method: eval_fast
No description available.


## scat2D.py
Class: scat2D
No description available.
Method: __init__
No description available.
Method: fill
No description available.
Class: funct
No description available.
Method: __init__
No description available.


## scat_cov.py
Class: scat_cov
No description available.
Method: __init__
No description available.
Method: numpy
No description available.
Method: constant
No description available.
Method: flatten
No description available.
Method: flattenMask
No description available.
Method: get_S0
No description available.
Method: get_S1
No description available.
Method: get_P00
No description available.
Method: reset_P00
No description available.
Method: get_C01
No description available.
Method: get_C10
No description available.
Method: get_C11
No description available.
Method: get_j_idx
No description available.
Method: get_jc11_idx
No description available.
Method: __add__
No description available.
Method: relu
No description available.
Method: __radd__
No description available.
Method: __truediv__
No description available.
Method: __rtruediv__
No description available.
Method: __rsub__
No description available.
Method: __sub__
No description available.
Method: domult
No description available.
Method: dodiv
No description available.
Method: domin
No description available.
Method: doadd
No description available.
Method: __mul__
No description available.
Method: __rmul__
No description available.
Method: interp
No description available.
Method: plot
No description available.
Method: get_np
No description available.
Method: save
No description available.
Method: read
No description available.
Method: std
No description available.
Method: mean
No description available.
Method: initdx
No description available.
Method: iso_mean
No description available.
Method: iso_std
No description available.
Method: get_nscale
No description available.
Method: get_norient
No description available.
Method: add_data_from_log_slope
No description available.
Method: add_data_from_slope
No description available.
Method: up_grade
No description available.
Class: funct
No description available.
Method: fill
No description available.
Method: moments
No description available.
Method: eval
Calculates the scattering correlations for a batch of images. Mean are done over pixels.
mean of modulus:
                S1 = <|I * Psi_j3|>
     Normalization : take the log
power spectrum:
                P00 = <|I * Psi_j3|^2>
    Normalization : take the log
orig. x modulus:
                C01 = < (I * Psi)_j3 x (|I * Psi_j2| * Psi_j3)^* >
     Normalization : divide by (P00_j2 * P00_j3)^0.5
modulus x modulus:
                C11 = <(|I * psi1| * psi3)(|I * psi2| * psi3)^*>
     Normalization : divide by (P00_j1 * P00_j2)^0.5
Parameters
----------
image1: tensor
    Image on which we compute the scattering coefficients [Nbatch, Npix, 1, 1]
image2: tensor
    Second image. If not None, we compute cross-scattering covariance coefficients.
mask:
norm: None or str
    If None no normalization is applied, if 'auto' normalize by the reference P00,
    if 'self' normalize by the current P00.
all_cross: False or True
    If False compute all the coefficient even the Imaginary part,
    If True return only the terms computable in the auto case.
Returns
-------
S1, P00, C01, C11 normalized
Method: clean_norm
No description available.
Method: _compute_C01
Compute the C01 coefficients (auto or cross)
C01 = < (Ia * Psi)_j3 x (|Ib * Psi_j2| * Psi_j3)^* >_pix
Parameters
----------
Returns
-------
cc01, sc01: real and imag parts of C01 coeff
Method: _compute_C11
No description available.
Method: square
No description available.
Method: sqrt
No description available.
Method: reduce_mean
No description available.
Method: reduce_sum
No description available.
Method: ldiff
No description available.
Method: log
No description available.
Method: std
No description available.
Method: eval_comp_fast
No description available.
Method: eval_fast
No description available.


## scat_cov1D.py
Class: scat_cov1D
No description available.
Method: __init__
No description available.
Method: numpy
No description available.
Method: constant
No description available.
Method: get_S1
No description available.
Method: get_P00
No description available.
Method: reset_P00
No description available.
Method: get_C01
No description available.
Method: get_C10
No description available.
Method: get_C11
No description available.
Method: get_j_idx
No description available.
Method: get_jc11_idx
No description available.
Method: __add__
No description available.
Method: relu
No description available.
Method: __radd__
No description available.
Method: __truediv__
No description available.
Method: __rtruediv__
No description available.
Method: __rsub__
No description available.
Method: __sub__
No description available.
Method: domult
No description available.
Method: dodiv
No description available.
Method: domin
No description available.
Method: doadd
No description available.
Method: __mul__
No description available.
Method: __rmul__
No description available.
Method: interp
No description available.
Method: plot
No description available.
Method: get_np
No description available.
Method: save
No description available.
Method: read
No description available.
Method: std
No description available.
Method: mean
No description available.
Method: initdx
No description available.
Method: iso_mean
No description available.
Method: iso_std
No description available.
Method: get_nscale
No description available.
Method: get_norient
No description available.
Method: add_data_from_log_slope
No description available.
Method: add_data_from_slope
No description available.
Method: up_grade
No description available.
Class: funct
No description available.
Method: fill
No description available.
Method: ud_grade
No description available.
Method: up_grade
No description available.
Method: smooth
No description available.
Method: convol
No description available.
Method: eval
Calculates the scattering correlations for a batch of images. Mean are done over pixels.
mean of modulus:
                S1 = <|I * Psi_j3|>
     Normalization : take the log
power spectrum:
                P00 = <|I * Psi_j3|^2>
    Normalization : take the log
orig. x modulus:
                C01 = < (I * Psi)_j3 x (|I * Psi_j2| * Psi_j3)^* >
     Normalization : divide by (P00_j2 * P00_j3)^0.5
modulus x modulus:
                C11 = <(|I * psi1| * psi3)(|I * psi2| * psi3)^*>
     Normalization : divide by (P00_j1 * P00_j2)^0.5
Parameters
----------
image1: tensor
    Image on which we compute the scattering coefficients [Nbatch, Npix, 1, 1]
image2: tensor
    Second image. If not None, we compute cross-scattering covariance coefficients.
mask:
norm: None or str
    If None no normalization is applied, if 'auto' normalize by the reference P00,
    if 'self' normalize by the current P00.
all_cross: False or True
    If False compute all the coefficient even the Imaginary part,
    If True return only the terms computable in the auto case.
Returns
-------
S1, P00, C01, C11 normalized
Method: clean_norm
No description available.
Method: _compute_C01
Compute the C01 coefficients (auto or cross)
C01 = < (Ia * Psi)_j3 x (|Ib * Psi_j2| * Psi_j3)^* >_pix
Parameters
----------
Returns
-------
cc01, sc01: real and imag parts of C01 coeff
Method: _compute_C11
No description available.
Method: square
No description available.
Method: sqrt
No description available.
Method: reduce_mean
No description available.
Method: reduce_sum
No description available.
Method: ldiff
No description available.
Method: log
No description available.
Method: eval_comp_fast
No description available.
Method: eval_fast
No description available.


## scat_cov2D.py
Class: scat_cov2D
No description available.
Method: __init__
No description available.
Method: fill
No description available.
Class: funct
No description available.
Method: __init__
No description available.


## scat_cov_map.py
Class: scat_cov_map
No description available.
Method: __init__
No description available.
Method: fill
No description available.
Class: funct
No description available.
Method: __init__
No description available.


## scat_cov_map2D.py
Class: scat_cov_map
No description available.
Method: __init__
No description available.
Method: fill
No description available.
Class: funct
No description available.
Method: __init__
No description available.


