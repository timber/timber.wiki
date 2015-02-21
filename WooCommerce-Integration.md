Someone who has done Timber/WooCommerce integration: help us get this started!

# Point of entry - main WooCommerce PHP file
The first step to get your WooCommerce project integrated with Timber is creating a file named `woocommerce.php` in the root of your theme. That will establish the context and data to be passed to your twig files:

```php
<?php

if (!class_exists('Timber')){
    echo 'Timber not activated. Make sure you activate the plugin in <a href="/wp-admin/plugins.php#timber">/wp-admin/plugins.php</a>';
    return;
}

$context            = Timber::get_context();
$context['sidebar'] = Timber::get_widgets('shop-sidebar');

if (is_singular('product')) {

    $context['post']    = Timber::get_post();
    $product            = get_product( $context['post']->ID );
    $context['product'] = $product;

    Timber::render('views/woo/single-product.twig', $context);

} else {

    $posts = Timber::get_posts();
    $context['products'] = $posts;

    if ( is_product_category() ) {
        $queried_object = get_queried_object();
        $term_id = $queried_object->term_id;
        $context['category'] = get_term( $term_id, 'product_cat' );
        $context['title'] = single_term_title('', false);
    }

    Timber::render('views/woo/archive.twig', $context);

}
```

You will now need the two twig files loaded from `woocommerce.php`:

## Archives
Create a Twig file accordingly to the location asked by the above file, in this example that would be `views/woo/archive.twig`:

```twig
{% extends "base.twig" %}

{% block content %}

    {% do action('woocommerce_before_main_content') %}

    <div class="before-shop-loop">
        {% do action( 'woocommerce_before_shop_loop') %}
    </div>

    <div class="loop">
        {% for post in products %}

            {% include ["partials/tease-product.twig"] %}

        {% endfor %}
    </div>

    {% do action('woocommerce_after_shop_loop') %}
    {% do action('woocommerce_after_main_content') %}

{% endblock  %}
```
You'll notice the inclusion of several woocommerce's default hooks, which you'll need to keep the integration seamless and allow any WooCommerce extension plugin to still work.

Next, we'll take care of the single product view.

## Single Product
Create a Twig file accordingly to the location asked by the above file, in this example that would be `views/woo/single-product.twig`:

```twig
{% extends "base.twig" %}

{% block content %}

    {% do action('woocommerce_before_single_product') %}

    <article itemscope itemtype="http://schema.org/Product" class="single-product-details {{post.class}}">

        <div class="entry-images">
            {% do action('woocommerce_before_single_product_summary') %}
            <img src="{{ post.thumbnail.src('shop_single') }}" />
        </div>

        <div class="summary entry-summary">
            {% do action('woocommerce_single_product_summary') %}
        </div>

        {% do action('woocommerce_after_single_product_summary') %}

        <meta itemprop="url" content="{{ post.link }}" />

    </article>

    {% do action('woocommerce_after_single_product') %}

{% endblock  %}
```

Again we are keep things simple by using WooCommerce's default hooks. 