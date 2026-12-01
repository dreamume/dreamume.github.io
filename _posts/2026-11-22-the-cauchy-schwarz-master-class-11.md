---
layout:     post
title:      "The Cauchy-Schwarz master class(Chapter 11) by Steele"
subtitle:   "Hardy's Inequality and the Flop"
thumbnail-img: ""
date:       2026-11-22 16:27
author:     "dreamume"
tags: 		[elementary]
category:   maths
---
<head>
    <script src="https://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS-MML_HTMLorMML" type="text/javascript"></script>
    <script type="text/x-mathjax-config">
        MathJax.Hub.Config({
            tex2jax: {
            skipTags: ['script', 'noscript', 'style', 'textarea', 'pre'],
            inlineMath: [['$','$']]
            }
        });
    </script>
</head>

# Table of Contents



Hardy's Inequality: 每个 $ f: (0, T) \\to \\mathbb{R} $ 的积分函数满足不等式：

$ \\int^{T}_ {0} \\{ \\frac{1}{x} \\int^{x}_ {0} f(u)du \\}^{2} dx \\le 4 \\int^{T}_ {0} f^{2}(x) dx $

The Discrete Hardy Inequality: 对任意非负实数序列 $ a_ {1}, a_ {2}, \\ldots, a_ {N} $，有不等式：

$ \\sum^{N}_ {n=1}\\{ \\frac{1}{n} (a_ {1} + a_ {2} + \\cdots + a_ {n}) \\}^{2} \\le 4 \\sum^{N} _{n=1} a^{2}_ {n} $

Carleson's Convexity Inequality: 如果 $ \\varphi : [0, \\infty) \\to \\mathbb{R} $ 是凸的，且 $ \\varphi(0) = 0 $，则对所有 $ -1 < \\alpha < \\infty $ 有积分边界：

$ I = \\int^{\\infty} _ {0} x^{\\alpha} exp\\left( - \\frac{\\varphi(x)}{x} \\right) dx \\le e^{\\alpha+1} \\int^{\\infty} _{0} x^{\\alpha} exp( - \\varphi^{\\prime}(x)) dx $
