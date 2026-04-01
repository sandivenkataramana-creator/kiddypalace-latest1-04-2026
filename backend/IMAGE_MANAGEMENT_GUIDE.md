/**
 * COMPREHENSIVE IMAGE MANAGEMENT GUIDE
 * This document explains how images are managed in the KiddyPalace system
 */

# Product Image Management System - Complete Guide

## 📊 Database Structure

### 1. Products Table
```
- id: Primary key
- image_url: Primary/thumbnail image (VARCHAR) - Used for product list display
- name: Product name
- description: Product details
- price: Product price
- ... other fields
```

### 2. Product_Images Table
```
- id: Primary key
- product_id: Foreign key to products table
- image_url: Full path to image (e.g., /uploads/products/filename.jpg)
- sort_order: Determines image display order (0 = first, 1 = second, etc.)
- created_at: Timestamp
```

## 🎯 Image Management Rules

### RULE 1: Every Product Must Have a Primary Image
- The first image (sort_order = 0) in product_images should match products.image_url
- This ensures consistency between product list and product details

### RULE 2: Products Should Have Multiple Images
- Minimum: 1 image (stored in both products.image_url AND product_images with sort_order=0)
- Recommended: 2-5 images per product
- All additional images stored in product_images with sort_order >= 1

### RULE 3: Image URLs Should Be Consistent
- All image URLs should start with /uploads/products/
- Format: /uploads/products/FILENAME.jpg (or .jpeg, .png, etc.)
- Images are stored physically in: backend/uploads/products/

## 🔄 Data Flow

### When Adding a New Product:
1. User uploads 1-5 images
2. Backend receives files via multer
3. Save primary image path to products.image_url
4. Save ALL images to product_images table with sort_order 0,1,2,3,4
5. Return product with ID and image URLs

### When Fetching Product List (getAllProducts):
1. Query products table with filter (optional)
2. For each product, get FIRST image from product_images (sort_order=0)
3. Return product with image_url for thumbnail

### When Fetching Product Details (getProductById):
1. Query single product from products table
2. Get ALL images from product_images ordered by sort_order
3. Return product.product_images array with all images

### When Uploading Additional Images:
1. Get max sort_order from existing product_images
2. Add new images with sort_order = max + 1, max + 2, etc.
3. Optionally update products.image_url if changing primary image

## ✅ Frontend Implementation

### Product List Page (displays thumbnails):
```javascript
// Uses products.image_url or first image from product_images
const thumbnailUrl = product.image_url || 
  (product.product_images?.[0]?.image_url);
```

### Product Details Page (displays all images):
```javascript
// Uses product_images array
const allImages = product.product_images || [];
// Display gallery with all images
```

## 🛠️ Database Maintenance

### Check for Image Issues:
```bash
node scripts/diagnoseImageIssues.js
```

### Fix Identified Issues:
```bash
node scripts/fixImageIssues.js
```

### Validate All Images:
```bash
node scripts/validateImages.js
```

## 📝 Best Practices

1. **Always upload multiple images** when creating products
2. **Set the most important image as primary** (sort_order=0)
3. **Verify images appear in both list and details** after upload
4. **Run diagnostic scripts** regularly to catch inconsistencies
5. **Delete/update images** should maintain sort_order consistency

## 🚨 Common Issues & Fixes

### Issue 1: Images show in product list but not in details
- **Cause**: product_images table might be empty
- **Fix**: Upload images again using the image upload feature

### Issue 2: Images show in details but not in product list
- **Cause**: products.image_url is NULL
- **Fix**: Run fixImageIssues.js to sync primary image

### Issue 3: Different images in list vs details
- **Cause**: products.image_url doesn't match first product_images
- **Fix**: Run fixImageIssues.js to synchronize

### Issue 4: Product has only one image but should have multiple
- **Cause**: Only uploaded via old system or didn't upload multiple
- **Fix**: Use the "+" button on product details to add more images

## 📱 API Endpoints

### GET /api/products
- Returns: All products with first image (image_url)
- Used by: Product list/home page

### GET /api/products/:id
- Returns: Single product with product_images array (all images)
- Used by: Product details page

### POST /api/products
- Upload: Multiple images at product creation
- Saves: Primary image to products.image_url, all images to product_images

### POST /api/products/:id/images
- Upload: Additional images after product creation
- Saves: New images to product_images with sequential sort_order

## 🎓 Summary

**Always remember:** 
- **Product List** = Shows first image from product_images (thumbnail)
- **Product Details** = Shows ALL images from product_images (gallery)
- **Consistency** = products.image_url should always match product_images (sort_order=0)
