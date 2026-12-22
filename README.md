<!--

@license Apache-2.0

Copyright (c) 2025 The Stdlib Authors.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

   http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

-->


<details>
  <summary>
    About stdlib...
  </summary>
  <p>We believe in a future in which the web is a preferred environment for numerical computation. To help realize this future, we've built stdlib. stdlib is a standard library, with an emphasis on numerical and scientific computation, written in JavaScript (and C) for execution in browsers and in Node.js.</p>
  <p>The library is fully decomposable, being architected in such a way that you can swap out and mix and match APIs and functionality to cater to your exact preferences and use cases.</p>
  <p>When you use stdlib, you can be absolutely certain that you are using the most thorough, rigorous, well-written, studied, documented, tested, measured, and high-quality code out there.</p>
  <p>To join us in bringing numerical computing to the web, get started by checking us out on <a href="https://github.com/stdlib-js/stdlib">GitHub</a>, and please consider <a href="https://opencollective.com/stdlib">financially supporting stdlib</a>. We greatly appreciate your continued support!</p>
</details>

# dcovarmtk

[![NPM version][npm-image]][npm-url] [![Build Status][test-image]][test-url] [![Coverage Status][coverage-image]][coverage-url] <!-- [![dependencies][dependencies-image]][dependencies-url] -->

> Calculate the [covariance][covariance] of two one-dimensional double-precision floating-point ndarrays provided known means and using a one-pass textbook algorithm.

<section class="intro">

The population [covariance][covariance] of two finite size populations of size `N` is given by

<!-- <equation class="equation" label="eq:population_covariance" align="center" raw="\operatorname{\mathrm{cov_N}} = \frac{1}{N} \sum_{i=0}^{N-1} (x_i - \mu_x)(y_i - \mu_y)" alt="Equation for the population covariance."> -->

```math
\mathop{\mathrm{\mathrm{cov_N}}} = \frac{1}{N} \sum_{i=0}^{N-1} (x_i - \mu_x)(y_i - \mu_y)
```

<!-- <div class="equation" align="center" data-raw-text="\operatorname{\mathrm{cov_N}} = \frac{1}{N} \sum_{i=0}^{N-1} (x_i - \mu_x)(y_i - \mu_y)" data-equation="eq:population_covariance">
    <img src="https://cdn.jsdelivr.net/gh/stdlib-js/stdlib@0814dde581658b5ef3112f3cb16469e390d02529/lib/node_modules/@stdlib/stats/base/ndarray/dcovarmtk/docs/img/equation_population_covariance.svg" alt="Equation for the population covariance.">
    <br>
</div> -->

<!-- </equation> -->

where the population means are given by

<!-- <equation class="equation" label="eq:population_mean_for_x" align="center" raw="\mu_x = \frac{1}{N} \sum_{i=0}^{N-1} x_i" alt="Equation for the population mean for first array."> -->

```math
\mu_x = \frac{1}{N} \sum_{i=0}^{N-1} x_i
```

<!-- <div class="equation" align="center" data-raw-text="\mu_x = \frac{1}{N} \sum_{i=0}^{N-1} x_i" data-equation="eq:population_mean_for_x">
    <img src="https://cdn.jsdelivr.net/gh/stdlib-js/stdlib@0814dde581658b5ef3112f3cb16469e390d02529/lib/node_modules/@stdlib/stats/base/ndarray/dcovarmtk/docs/img/equation_population_mean_for_x.svg" alt="Equation for the population mean for first array.">
    <br>
</div> -->

<!-- </equation> -->

and

<!-- <equation class="equation" label="eq:population_mean_for_y" align="center" raw="\mu_y = \frac{1}{N} \sum_{i=0}^{N-1} y_i" alt="Equation for the population mean for second array."> -->

```math
\mu_y = \frac{1}{N} \sum_{i=0}^{N-1} y_i
```

<!-- <div class="equation" align="center" data-raw-text="\mu_y = \frac{1}{N} \sum_{i=0}^{N-1} y_i" data-equation="eq:population_mean_for_y">
    <img src="https://cdn.jsdelivr.net/gh/stdlib-js/stdlib@0814dde581658b5ef3112f3cb16469e390d02529/lib/node_modules/@stdlib/stats/base/ndarray/dcovarmtk/docs/img/equation_population_mean_for_y.svg" alt="Equation for the population mean for second array.">
    <br>
</div> -->

<!-- </equation> -->

Often in the analysis of data, the true population [covariance][covariance] is not known _a priori_ and must be estimated from samples drawn from population distributions. If one attempts to use the formula for the population [covariance][covariance], the result is biased and yields a **biased sample covariance**. To compute an **unbiased sample covariance** for samples of size `n`,

<!-- <equation class="equation" label="eq:unbiased_sample_covariance" align="center" raw="\operatorname{\mathrm{cov_n}} = \frac{1}{n-1} \sum_{i=0}^{n-1} (x_i - \bar{x}_n)(y_i - \bar{y}_n)" alt="Equation for computing an unbiased sample variance."> -->

```math
\mathop{\mathrm{\mathrm{cov_n}}} = \frac{1}{n-1} \sum_{i=0}^{n-1} (x_i - \bar{x}_n)(y_i - \bar{y}_n)
```

<!-- <div class="equation" align="center" data-raw-text="\operatorname{\mathrm{cov_n}} = \frac{1}{n-1} \sum_{i=0}^{n-1} (x_i - \bar{x}_n)(y_i - \bar{y}_n)" data-equation="eq:unbiased_sample_covariance">
    <img src="https://cdn.jsdelivr.net/gh/stdlib-js/stdlib@0814dde581658b5ef3112f3cb16469e390d02529/lib/node_modules/@stdlib/stats/base/ndarray/dcovarmtk/docs/img/equation_unbiased_sample_covariance.svg" alt="Equation for computing an unbiased sample variance.">
    <br>
</div> -->

<!-- </equation> -->

where sample means are given by

<!-- <equation class="equation" label="eq:sample_mean_for_x" align="center" raw="\bar{x} = \frac{1}{n} \sum_{i=0}^{n-1} x_i" alt="Equation for the sample mean for first array."> -->

```math
\bar{x} = \frac{1}{n} \sum_{i=0}^{n-1} x_i
```

<!-- <div class="equation" align="center" data-raw-text="\bar{x} = \frac{1}{n} \sum_{i=0}^{n-1} x_i" data-equation="eq:sample_mean_for_x">
    <img src="https://cdn.jsdelivr.net/gh/stdlib-js/stdlib@0814dde581658b5ef3112f3cb16469e390d02529/lib/node_modules/@stdlib/stats/base/ndarray/dcovarmtk/docs/img/equation_sample_mean_for_x.svg" alt="Equation for the sample mean for first array.">
    <br>
</div> -->

<!-- </equation> -->

and

<!-- <equation class="equation" label="eq:sample_mean_for_y" align="center" raw="\bar{y} = \frac{1}{n} \sum_{i=0}^{n-1} y_i" alt="Equation for the sample mean for second array."> -->

```math
\bar{y} = \frac{1}{n} \sum_{i=0}^{n-1} y_i
```

<!-- <div class="equation" align="center" data-raw-text="\bar{y} = \frac{1}{n} \sum_{i=0}^{n-1} y_i" data-equation="eq:sample_mean_for_y">
    <img src="https://cdn.jsdelivr.net/gh/stdlib-js/stdlib@0814dde581658b5ef3112f3cb16469e390d02529/lib/node_modules/@stdlib/stats/base/ndarray/dcovarmtk/docs/img/equation_sample_mean_for_y.svg" alt="Equation for the sample mean for second array.">
    <br>
</div> -->

<!-- </equation> -->

The use of the term `n-1` is commonly referred to as Bessel's correction. Depending on the characteristics of the population distributions, other correction factors (e.g., `n-1.5`, `n+1`, etc) can yield better estimators.

</section>

<!-- /.intro -->



<section class="usage">

## Usage

To use in Observable,

```javascript
dcovarmtk = require( 'https://cdn.jsdelivr.net/gh/stdlib-js/stats-base-ndarray-dcovarmtk@umd/browser.js' )
```

To vendor stdlib functionality and avoid installing dependency trees for Node.js, you can use the UMD server build:

```javascript
var dcovarmtk = require( 'path/to/vendor/umd/stats-base-ndarray-dcovarmtk/index.js' )
```

To include the bundle in a webpage,

```html
<script type="text/javascript" src="https://cdn.jsdelivr.net/gh/stdlib-js/stats-base-ndarray-dcovarmtk@umd/browser.js"></script>
```

If no recognized module system is present, access bundle contents via the global scope:

```html
<script type="text/javascript">
(function () {
    window.dcovarmtk;
})();
</script>
```

#### dcovarmtk( arrays )

Computes the covariance of two one-dimensional double-precision floating-point ndarrays provided known means and using a one-pass textbook algorithm.

```javascript
var Float64Vector = require( '@stdlib/ndarray-vector-float64' );
var Float64Tensor0D = require( '@stdlib/ndarray-tensor0d-float64' );

var x = new Float64Vector( [ 1.0, -2.0, 2.0 ] );
var y = new Float64Vector( [ 2.0, -2.0, 1.0 ] );

var correction = new Float64Tensor0D( 1.0 );
var meanx = new Float64Tensor0D( 1.0/3.0 );
var meany = new Float64Tensor0D( 1.0/3.0 );

var v = dcovarmtk( [ x, y, correction, meanx, meany ] );
// returns ~3.8333
```

The function has the following parameters:

-   **arrays**: array-like object containing the following ndarrays:

    -   first one-dimensional input ndarray.
    -   second one-dimensional input ndarray.
    -   a zero-dimensional ndarray specifying the degrees of freedom adjustment. Setting this parameter to a value other than `0` has the effect of adjusting the divisor during the calculation of the [covariance][covariance] according to `N-c` where `c` corresponds to the provided degrees of freedom adjustment and `N` corresponds to the number of elements in each input ndarray. When computing the population [covariance][covariance], setting this parameter to `0` is the standard choice (i.e., the provided arrays contain data constituting entire populations). When computing the unbiased sample [covariance][covariance], setting this parameter to `1` is the standard choice (i.e., the provided arrays contain data sampled from larger populations; this is commonly referred to as Bessel's correction).
    -   a zero-dimensional ndarray specifying the mean of the first one-dimensional ndarray.
    -   a zero-dimensional ndarray specifying the mean of the second one-dimensional ndarray.

</section>

<!-- /.usage -->

<section class="notes">

## Notes

-   Both input ndarrays should have the same number of elements.
-   If provided empty one-dimensional ndarrays, the function returns `NaN`.

</section>

<!-- /.notes -->

<section class="examples">

## Examples

<!-- eslint no-undef: "error" -->

```html
<!DOCTYPE html>
<html lang="en">
<body>
<script type="text/javascript" src="https://cdn.jsdelivr.net/gh/stdlib-js/random-discrete-uniform@umd/browser.js"></script>
<script type="text/javascript" src="https://cdn.jsdelivr.net/gh/stdlib-js/ndarray-to-array@umd/browser.js"></script>
<script type="text/javascript" src="https://cdn.jsdelivr.net/gh/stdlib-js/ndarray-tensor0d-float64@umd/browser.js"></script>
<script type="text/javascript" src="https://cdn.jsdelivr.net/gh/stdlib-js/stats-base-ndarray-dcovarmtk@umd/browser.js"></script>
<script type="text/javascript">
(function () {

// Define array options:
var opts = {
    'dtype': 'float64'
};

// Create one-dimensional ndarrays containing pseudorandom numbers:
var x = discreteUniform( [ 10 ], -50, 50, opts );
console.log( ndarray2array( x ) );

var y = discreteUniform( [ 10 ], -50, 50, opts );
console.log( ndarray2array( y ) );

// Specify the degrees of freedom adjustment:
var correction = new Float64Tensor0D( 1.0 );

// Specify the known means:
var meanx = new Float64Tensor0D( 0.0 );
var meany = new Float64Tensor0D( 0.0 );

// Calculate the sample covariance:
var v = dcovarmtk( [ x, y, correction, meanx, meany ] );
console.log( v );

})();
</script>
</body>
</html>
```

</section>

<!-- /.examples -->

<!-- Section for related `stdlib` packages. Do not manually edit this section, as it is automatically populated. -->

<section class="related">

</section>

<!-- /.related -->

<!-- Section for all links. Make sure to keep an empty line after the `section` element and another before the `/section` close. -->


<section class="main-repo" >

* * *

## Notice

This package is part of [stdlib][stdlib], a standard library for JavaScript and Node.js, with an emphasis on numerical and scientific computing. The library provides a collection of robust, high performance libraries for mathematics, statistics, streams, utilities, and more.

For more information on the project, filing bug reports and feature requests, and guidance on how to develop [stdlib][stdlib], see the main project [repository][stdlib].

#### Community

[![Chat][chat-image]][chat-url]

---

## License

See [LICENSE][stdlib-license].


## Copyright

Copyright &copy; 2016-2026. The Stdlib [Authors][stdlib-authors].

</section>

<!-- /.stdlib -->

<!-- Section for all links. Make sure to keep an empty line after the `section` element and another before the `/section` close. -->

<section class="links">

[npm-image]: http://img.shields.io/npm/v/@stdlib/stats-base-ndarray-dcovarmtk.svg
[npm-url]: https://npmjs.org/package/@stdlib/stats-base-ndarray-dcovarmtk

[test-image]: https://github.com/stdlib-js/stats-base-ndarray-dcovarmtk/actions/workflows/test.yml/badge.svg?branch=main
[test-url]: https://github.com/stdlib-js/stats-base-ndarray-dcovarmtk/actions/workflows/test.yml?query=branch:main

[coverage-image]: https://img.shields.io/codecov/c/github/stdlib-js/stats-base-ndarray-dcovarmtk/main.svg
[coverage-url]: https://codecov.io/github/stdlib-js/stats-base-ndarray-dcovarmtk?branch=main

<!--

[dependencies-image]: https://img.shields.io/david/stdlib-js/stats-base-ndarray-dcovarmtk.svg
[dependencies-url]: https://david-dm.org/stdlib-js/stats-base-ndarray-dcovarmtk/main

-->

[chat-image]: https://img.shields.io/badge/zulip-join_chat-brightgreen.svg
[chat-url]: https://stdlib.zulipchat.com

[stdlib]: https://github.com/stdlib-js/stdlib

[stdlib-authors]: https://github.com/stdlib-js/stdlib/graphs/contributors

[umd]: https://github.com/umdjs/umd
[es-module]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules

[deno-url]: https://github.com/stdlib-js/stats-base-ndarray-dcovarmtk/tree/deno
[deno-readme]: https://github.com/stdlib-js/stats-base-ndarray-dcovarmtk/blob/deno/README.md
[umd-url]: https://github.com/stdlib-js/stats-base-ndarray-dcovarmtk/tree/umd
[umd-readme]: https://github.com/stdlib-js/stats-base-ndarray-dcovarmtk/blob/umd/README.md
[esm-url]: https://github.com/stdlib-js/stats-base-ndarray-dcovarmtk/tree/esm
[esm-readme]: https://github.com/stdlib-js/stats-base-ndarray-dcovarmtk/blob/esm/README.md
[branches-url]: https://github.com/stdlib-js/stats-base-ndarray-dcovarmtk/blob/main/branches.md

[stdlib-license]: https://raw.githubusercontent.com/stdlib-js/stats-base-ndarray-dcovarmtk/main/LICENSE

[covariance]: https://en.wikipedia.org/wiki/Covariance

</section>

<!-- /.links -->
