### 1. Global
#### 1.1 Create new product liquid template called 'skyou.metafields' and add this code to it:
```
{% layout none %}
{{ product.metafields.skyou-st | json }}
```
![](https://cdn.shopify.com/s/files/1/1227/1058/files/SKYOU-Step-1.jpg?14686276732756990197)

### 2. Product page
#### 2.1. Product image. 
Find the CSS container where the default product image is loading and replace it with this code:
```
<!-- SKYOU SHOPPER TOOL START -->
{% if product.metafields.skyou-st.st_version == "1" %}
<script type="text/javascript" src="{{ product.metafields.skyou-st.st_shopper_tool_resources_url }}shopper-tool-shopify-opt.js"></script>
<script type="text/javascript" >
$(function() {
	skyou.st.ShopperToolShopify().renderOnPage(
		"{{ product.metafields.skyou-st.st_design_resources_url }}",
		"{{ product.metafields.skyou-st.st_design_tool_resources_url }}",
		"{{ product.metafields.skyou-st.st_product_code }}",
		"{{ product.metafields.skyou-st.st_background_colors }}",
		window.location.search,
		$("#stViewAttach-{{product.id}}"),
		$("#stControlsAttach-{{product.id}}"),
		$("#stOptionsAttach-{{product.id}}"),
		$("#stCartAttach-{{product.id}}")
	);
})
</script>
<div class="stImageView" style="float: right" >
	<div id="stViewAttach-{{product.id}}" ></div>
	<div id="stControlsAttach-{{product.id}}" ></div>
</div>
{% else %}
<!-- SKYOU SHOPPER TOOL END -->
{% comment %} Default images code  {% endcomment %}

{% endif %}
```
![](https://cdn.shopify.com/s/files/1/1227/1058/files/Step-2-1-2.jpg?11529147126735491119)

Put your default image code after line (it will load default image for non-SKYOU products):
```
{% comment %} Default images code  {% endcomment %}
```
<img src="https://camo.githubusercontent.com/d0f10de2fa1f7a0f36b04b74cd650ba59573db05/68747470733a2f2f63646e2e73686f706966792e636f6d2f732f66696c65732f312f313232372f313035382f66696c65732f537465702d332e6a70673f39373730363931383336313833313531313034" alt="" data-canonical-src="https://cdn.shopify.com/s/files/1/1227/1058/files/Step-3.jpg?9770691836183151104" width="600" height="auto">

#### 2.2. Product swatches.
Find the container with product swatches and paste this code:

```
<!-- SKYOU SHOPPER TOOL START -->
{% if product.metafields.skyou-st.st_version == "1" %}
     <div class="stOptionsAttach" id="stOptionsAttach-{{product.id}}" style="margin-bottom: 16px" ></div>
     <div class="stCartAttach" id="stCartAttach-{{product.id}}" style="display: none" ></div>
{% endif %}
<!-- SKYOU SHOPPER TOOL END -->
```
![](https://cdn.shopify.com/s/files/1/1227/1058/files/Step-2--2.jpg?5184349752484394804)

### 2.3. Add to cart
#### 2.3.1. Form
Find your product form ID to use in next step (if there is no ID, you need to add an ID name)
![](https://cdn.shopify.com/s/files/1/1227/1058/files/Step-2-3-1-1.jpg?9171626913195471371)

#### 2.3.2. Submit button
Find submit button and using form ID from the previous step add this line (in our example ID is 'AddToCartForm'):
```
{% if product.metafields.skyou-st.st_version == "1" %}onclick="document.getElementById('AddToCartForm').submit(); return false;"{% endif %}
```

Before:
```
<button type="submit" name="add">
  <span id="AddToCartText">{{ 'products.product.add_to_cart' | t }}</span>
</button>
```

After:
```
<button type="submit" name="add" {% if product.metafields.skyou-st.st_version == "1" %} onclick="document.getElementById('AddToCartForm').submit(); return false;" {% endif %}>
  <span id="AddToCartText">{{ 'products.product.add_to_cart' | t }}</span>
</button>
```

### 3. Cart page
#### 3.1. Line items image
Open cart.liquid template, find where line_items for..in loop is presented, and paste this code:

```
{% if item.product.metafields.skyou-st.st_version == "1" %}
	{% assign st_n = st_n | plus: 1 %}
	<a id="stCartCanvas{{ st_n }}"  href="{{ item.url | within: collections.all }}&color={{ item.properties.color }}" class="cart__image" ></a>
	<script type="text/javascript" src="{{ item.product.metafields.skyou-st.st_shopper_tool_resources_url }}shopper-tool-shopify-opt.js"></script>
	<script type="text/javascript" >
	  $(function() { 
		skyou.st.ShopperToolShopify().renderInCart(
		  "{{ item.product.metafields.skyou-st.st_design_resources_url }}",
		  "{{ item.product.metafields.skyou-st.st_design_tool_resources_url }}",
		  "{{ item.product.metafields.skyou-st.st_product_code }}",
		  "{{ item.product.metafields.skyou-st.st_background_colors }}",
		  "{{ item.properties.color }}",
		  $("#stCartCanvas{{ st_n }}")
		);
	  })
	</script>
{% else %}
<!-- SKYOU SHOPPER TOOL END -->
{% comment %} Default images code  {% endcomment %}

{% endif %}
```
You will need to add back the default code (that was originally there) after "Default line item code"
See the Before and After below:

Before:

![](https://cdn.shopify.com/s/files/1/1227/1058/files/SKYOU-Step-8_2c336092-7c59-4bfa-ae8e-43fff720854a.jpg?12733616634716486227)

After:

![](https://cdn.shopify.com/s/files/1/1227/1058/files/SKYOU-Step-9.jpg?8460427121450202142)

#### 3.2. Line items link
Replace line item link to match color

```
{% if item.product.metafields.skyou-st.st_version == "1" %}
	<a href="{{ item.url | within: collections.all }}&color={{ item.properties.color }}">{{ item.product.title }}</a>
{% else %}
	<a href="{{ item.url | within: collections.all }}">{{ item.title }}</a>
{% endif %}
```


### 4. Styling
Add these lines of code into your styles.css file:
```
.cart__image canvas,
.stImageView canvas { 
   max-width: 100%; 
   height: auto !important;
}
.stOptionsAttach div {
   vertical-align: top;
}
```

### 5. Emails
#### 5.1. Images
To show correct images on Order Confirmation / Shipping confirmation emails, you will need to replace the default line_item image code:

Order Confirmation Email:
```
<!-- SKYOU SHOPPER TOOL START -->
{% if line.product.metafields.skyou-st.st_version == "1" and line.properties.color %}
  <img src="{{ line.product.metafields.skyou-st.st_design_resources_url }}full0s-{{ line.properties.color }}.png" width="60" height="60" align="left" class="order-list__product-image" />
{% else %}
<!-- SKYOU SHOPPER TOOL END -->
  {% if line.image %}
    <img src="{{ line | img_url: 'compact_cropped' }}" align="left" width="60" height="60" class="order-list__product-image"/>
  {% endif %}
{% endif %}

```

Shipping Confirmation Email:
```
<!-- SKYOU SHOPPER TOOL START -->
{% if line.product.metafields.skyou-st.st_version == "1" and line.properties.color %}
  <img src="{{ line.product.metafields.skyou-st.st_design_resources_url }}full0s-{{ line.properties.color }}.png" width="60" height="60" align="left" class="order-list__product-image" />
{% else %}
<!-- SKYOU SHOPPER TOOL END -->
  {% if line.line_item.image %}
    <img src="{{ line.line_item | img_url: 'compact_cropped' }}" align="left" width="60" height="60" class="order-list__product-image"/>
  {% endif %}
{% endif %}

```

### 6. Checkout
Please note that checkout images are not customizable

### 7. Other
After switching store theme, changes needs to be done in newly published theme also