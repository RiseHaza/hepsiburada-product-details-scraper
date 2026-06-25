[Hepsiburada Product Details Scraper](https://apify.com/ecomscrape/hepsiburada-product-details-scraper?fpr=data)

# Contact

If you encounter any issues or need to exchange information, please feel free to contact us through the following link:

[My profile](https://apify.com/ecomscrape)

# **Hepsiburada Product Details Scraper: Extract E-commerce Data Efficiently**

## Introduction

Hepsiburada.com, Turkey's premier e-commerce platform often referred to as "the Amazon of Turkey," has been serving customers since 2000. With approximately 163 million products across 32 categories, Hepsiburada represents one of the most valuable data sources for market research, competitive analysis, and business intelligence in the Turkish e-commerce market.

The challenge many businesses face is efficiently extracting and analyzing the vast amount of product information available on this platform. Manual data collection is time-consuming and impractical when dealing with thousands of products. Our Hepsiburada Product Scraper addresses this challenge by providing an automated, reliable solution for comprehensive data extraction from Turkey's largest online marketplace.

## Scraper Overview

The Hepsiburada Product Scraper is a sophisticated data extraction tool designed specifically for Hepsiburada's unique website structure and anti-bot protection systems. This scraper efficiently navigates through product pages, extracting detailed information that enables businesses to make informed decisions about pricing, inventory, and market positioning.

**Key Strengths:**

- **Residential Proxy Support**: Built-in proxy rotation using Apify's residential proxy network to avoid detection
- **Comprehensive Data Extraction**: Captures all essential product information including variants, pricing, reviews, and merchant details
- **Robust Error Handling**: Advanced retry mechanisms ensure reliable data collection even when facing temporary access issues
- **Scalable Architecture**: Handles both single product extraction and bulk data collection efficiently

**Target Users:**

- E-commerce businesses conducting competitive analysis
- Market researchers studying Turkish consumer trends
- Inventory managers tracking product availability
- Price monitoring services
- Business analysts requiring comprehensive marketplace data

## Input and Output Format Details

Example url 1: [https://www.hepsiburada.com/gerber-organik-bugday-ve-yulafli-domates-havuc-ve-soganli-bebek-ve-kucuk-cocuk-atistirmaligi-35-gr-p-HBCV00000E7SNZ?magaza=Hepsiburada](https://www.hepsiburada.com/gerber-organik-bugday-ve-yulafli-domates-havuc-ve-soganli-bebek-ve-kucuk-cocuk-atistirmaligi-35-gr-p-HBCV00000E7SNZ?magaza=Hepsiburada)

Example url 2: [https://www.hepsiburada.com/hipp-organik-pirincli-elmali-bebek-gofreti-30-gr-p-HBCV000013MYLK](https://www.hepsiburada.com/hipp-organik-pirincli-elmali-bebek-gofreti-30-gr-p-HBCV000013MYLK)

Example url 3: [https://www.hepsiburada.com/og-natural-organik-irmik-ve-organik-bebek-biskuvi-seti-p-HBCV00005Q3OSD?magaza=Bebeklik%20Yay%C4%B1nc%C4%B1l%C4%B1k](https://www.hepsiburada.com/og-natural-organik-irmik-ve-organik-bebek-biskuvi-seti-p-HBCV00005Q3OSD?magaza=Bebeklik%20Yay%C4%B1nc%C4%B1l%C4%B1k)

Example Screenshot of product information page:

![](https://images.apifyusercontent.com/YoS8H4jh_bH44ILlS6VPumHqO5bozEyiYE3cK0PJ-FY/w:1800/cb:1/aHR0cHM6Ly9pLmliYi5jby94S2dmNTVXUi9TY3JlZW5zaG90LWZyb20tMjAyNS0wOC0yMS0xNS0zMi0xNC5wbmc.webp)

### Input Format

The scraper accepts a JSON configuration specifying the product URLs to extract data from, along with proxy settings and retry parameters:

```
{
  "max_retries_per_url": 2, // Maximum waiting time when accessing the links you provided.
  "proxy": { // Add a proxy to ensure that during the data collection process, you are not detected as a bot.
    "useApifyProxy": true,
    "apifyProxyGroups": [
      "RESIDENTIAL" 
    ],
    "apifyProxyCountry": "SG" // You should choose an Country that coincides with the Country you want to collect data from
  },
  "urls": [ // Links to product information pages.
    "https://www.hepsiburada.com/gerber-organik-bugday-ve-yulafli-domates-havuc-ve-soganli-bebek-ve-kucuk-cocuk-atistirmaligi-35-gr-p-HBCV00000E7SNZ?magaza=Hepsiburada",
    "https://www.hepsiburada.com/hipp-organik-pirincli-elmali-bebek-gofreti-30-gr-p-HBCV000013MYLK",
    "https://www.hepsiburada.com/og-natural-organik-irmik-ve-organik-bebek-biskuvi-seti-p-HBCV00005Q3OSD?magaza=Bebeklik%20Yay%C4%B1nc%C4%B1l%C4%B1k"
  ]
}
```

**Input Parameters Explained:**

- **max_retries_per_url**: Maximum number of retry attempts for each URL (recommended: 2-3)
- **proxy configuration**: Essential for avoiding bot detection; residential proxies from Singapore work well for Turkish sites
- **urls array**: List of Hepsiburada product page URLs to scrape

**Requirements and Limitations:**

- URLs must be valid Hepsiburada product pages
- Maximum recommended batch size: 100 URLs per run
- Proxy usage is highly recommended for consistent results

### Output Format

You get the output from the Stockx.com Product Details Page Scraper stored in a tab. The following is an example of the Information Fields collected after running the Actor.

```
[ // List of product information
 {
  "key_features": [],
  "base_url": "https://www.hepsiburada.com/gerber-organik-bugday-ve-yulafli-domates-havuc-ve-soganli-bebek-ve-kucuk-cocuk-atistirmaligi-35-gr-p-HBCV00000E7SNZ?magaza=Hepsiburada",
  "base_url_host_and_path": "https://www.hepsiburada.com/gerber-organik-bugday-ve-yulafli-domates-havuc-ve-soganli-bebek-ve-kucuk-cocuk-atistirmaligi-35-gr-p-HBCV00000E7SNZ",
  "base_url_query_params": {
    "magaza": "Hepsiburada"
  },
  "selected_variant": {
    "barcode": [
      "7613287207326"
    ],
    "displayable_without_listing": false,
    "freight": 1,
    "manufacturer_code": null,
    "marketing_labels": [
      "Books & Hobbies",
      "Anne Bebek",
      "SFT-GOOD10"
    ],
    "media": [
      {
        "is_default": true,
        "link_format": "https://productimages.hepsiburada.net/s/777/424-600/110000936769480.jpg",
        "sort_id": 1
      },
      {
        "is_default": false,
        "link_format": "https://productimages.hepsiburada.net/s/777/424-600/110000936769481.jpg",
        "sort_id": 2
      },
      {
        "is_default": false,
        "link_format": "https://productimages.hepsiburada.net/s/777/424-600/110000936769482.jpg",
        "sort_id": 3
      },
      {
        "is_default": false,
        "link_format": "https://productimages.hepsiburada.net/s/777/424-600/110000936769483.jpg",
        "sort_id": 4
      },
      {
        "is_default": false,
        "link_format": "https://productimages.hepsiburada.net/s/777/424-600/110000936769484.jpg",
        "sort_id": 5
      },
      {
        "is_default": false,
        "link_format": "https://productimages.hepsiburada.net/s/777/424-600/110000936769485.jpg",
        "sort_id": 6
      },
      {
        "is_default": false,
        "link_format": "https://productimages.hepsiburada.net/s/777/424-600/110000936769486.jpg",
        "sort_id": 7
      },
      {
        "is_default": false,
        "link_format": "https://productimages.hepsiburada.net/s/777/424-600/110000936769487.jpg",
        "sort_id": 8
      }
    ],
    "name": "Gerber Organik Buğday ve Yulaflı Domates Havuç ve Soğanlı Bebek ve Küçük Çocuk Atıştırmalığı 35 gr",
    "quality_score": 75.14,
    "quality_status": "GOOD",
    "sku": "HBCV00000E7SNZ",
    "suspension_detail": null,
    "tax_vat_rate": 1,
    "url": "https://www.hepsiburada.com/gerber-organik-bugday-ve-yulafli-domates-havuc-ve-soganli-bebek-ve-kucuk-cocuk-atistirmaligi-35-gr-p-HBCV00000E7SNZ",
    "variant_listing": [
      {
        "ai_based_shipment_day": 1,
        "available_warehouses": [],
        "buybox_alternatives": [
          {
            "algorithm_name": "mdc_model_v2",
            "buybox_order": 3,
            "buybox_score": -3.0478647114285726
          }
        ],
        "buybox_order": 3,
        "buybox_score": -3.0478647114285726,
        "campaign_ids": [],
        "campaign_text": null,
        "campaigns": [
          {
            "award_quantity": 9999,
            "campaign_id": "40970402",
            "campaign_text": null,
            "condition_amount": "1000.00",
            "condition_quantity": null,
            "content_type": "CRMPartnership",
            "content_type_id": 6,
            "discount": {
              "type": "Amount",
              "value": "150.00"
            },
            "end_date_time": "2025-08-25T20:59:23+00:00",
            "epic_name": "PaymentTypeCampaign",
            "epic_name_id": 4,
            "is_active": true,
            "ordering": {
              "advantage_group": 40,
              "advantage_order": 150,
              "campaign_group": 70
            },
            "payment_info": {
              "payment_campaign_text": "Visa ile 150 TL indirim",
              "payment_system_type_id": 1,
              "payment_system_type_name": "Visa"
            },
            "start_date_time": "2025-08-19T07:00:23+00:00",
            "target_group_id": null
          }
        ],
        "discount_rate_on_display": 9,
        "final_price_on_sale": 164.9,
        "is_bundle": false,
        "is_fulfilled_by_h_b": false,
        "jet_delivery_cities": [],
        "listing_id": "7efc9a02-429e-4c34-be47-2e0eeac5d267",
        "merchant_name": "Ambar Express",
        "metric_factor": null,
        "minimum_price": 181.9,
        "minimum_purchasable_quantity": 0,
        "pbs": 11.15,
        "pbs_alternatives": [
          {
            "pbs": 11.15,
            "version": "kaspi-online",
            "weight": 34
          },
          {
            "pbs": 7.150005,
            "version": "kaspi-online-v2",
            "weight": 33
          },
          {
            "pbs": 7.150005,
            "version": "kaspi-online-v3",
            "weight": 33
          }
        ],
        "pricing_source": null,
        "procurable": true,
        "shipping_profile_id": "e3a67c97-e427-11ed-99e1-2e7e2619412f",
        "warranty": {
          "period": 12,
          "type": "None"
        }
      },
      {
        "ai_based_shipment_day": null,
        "available_warehouses": [
          "0041",
          "HB35"
        ],
        "buybox_alternatives": [
          {
            "algorithm_name": "mdc_model_v2",
            "buybox_order": 1,
            "buybox_score": 4.529333766666667
          }
        ],
        "buybox_order": 1,
        "buybox_score": 4.529333766666667,
        "campaign_ids": [],
        "campaign_text": "3 Al 2 Öde",
        "campaigns": [
          {
            "award_quantity": 1,
            "campaign_id": "39444790",
            "campaign_text": "3 Al 2 Öde",
            "condition_amount": "0",
            "condition_quantity": 3,
            "content_type": "CategoryCampaign",
            "content_type_id": 3,
            "discount": {
              "type": "Rate",
              "value": "100.0"
            },
            "end_date_time": "2025-11-01T09:00:00+00:00",
            "epic_name": "CartCampaign",
            "epic_name_id": 23,
            "is_active": true,
            "ordering": {
              "advantage_group": 10,
              "advantage_order": 100000,
              "campaign_group": 9
            },
            "payment_info": {
              "payment_campaign_text": "",
              "payment_system_type_id": 0,
              "payment_system_type_name": ""
            },
            "start_date_time": "2025-07-22T06:30:00+00:00",
            "target_group_id": null
          },
          {
            "award_quantity": 9999,
            "campaign_id": "40970402",
            "campaign_text": null,
            "condition_amount": "1000.00",
            "condition_quantity": null,
            "content_type": "CRMPartnership",
            "content_type_id": 6,
            "discount": {
              "type": "Amount",
              "value": "150.00"
            },
            "end_date_time": "2025-08-25T20:59:23+00:00",
            "epic_name": "PaymentTypeCampaign",
            "epic_name_id": 4,
            "is_active": true,
            "ordering": {
              "advantage_group": 40,
              "advantage_order": 150,
              "campaign_group": 70
            },
            "payment_info": {
              "payment_campaign_text": "Visa ile 150 TL indirim",
              "payment_system_type_id": 1,
              "payment_system_type_name": "Visa"
            },
            "start_date_time": "2025-08-19T07:00:23+00:00",
            "target_group_id": null
          }
        ],
        "discount_rate_on_display": 0,
        "final_price_on_sale": 119,
        "is_bundle": false,
        "is_fulfilled_by_h_b": false,
        "jet_delivery_cities": [],
        "listing_id": "9cb361e5-5125-4280-935f-83d66b3937a5",
        "merchant_name": "Hepsiburada",
        "metric_factor": null,
        "minimum_price": 79.34,
        "minimum_purchasable_quantity": 0,
        "pbs": 11.5,
        "pbs_alternatives": [
          {
            "pbs": 11.5,
            "version": "kaspi-online",
            "weight": 34
          },
          {
            "pbs": 7.500005,
            "version": "kaspi-online-v2",
            "weight": 33
          },
          {
            "pbs": 7.500005,
            "version": "kaspi-online-v3",
            "weight": 33
          }
        ],
        "pricing_source": null,
        "procurable": true,
        "shipping_profile_id": "78dd1f87-f102-4cd8-a17b-c162dc12f083",
        "warranty": {
          "period": 12,
          "type": "None"
        }
      },
      {
        "ai_based_shipment_day": 2,
        "available_warehouses": [],
        "buybox_alternatives": [
          {
            "algorithm_name": "mdc_model_v2",
            "buybox_order": 2,
            "buybox_score": -1.3773033652100843
          }
        ],
        "buybox_order": 2,
        "buybox_score": -1.3773033652100843,
        "campaign_ids": [],
        "campaign_text": null,
        "campaigns": [
          {
            "award_quantity": 9999,
            "campaign_id": "40970402",
            "campaign_text": null,
            "condition_amount": "1000.00",
            "condition_quantity": null,
            "content_type": "CRMPartnership",
            "content_type_id": 6,
            "discount": {
              "type": "Amount",
              "value": "150.00"
            },
            "end_date_time": "2025-08-25T20:59:23+00:00",
            "epic_name": "PaymentTypeCampaign",
            "epic_name_id": 4,
            "is_active": true,
            "ordering": {
              "advantage_group": 40,
              "advantage_order": 150,
              "campaign_group": 70
            },
            "payment_info": {
              "payment_campaign_text": "Visa ile 150 TL indirim",
              "payment_system_type_id": 1,
              "payment_system_type_name": "Visa"
            },
            "start_date_time": "2025-08-19T07:00:23+00:00",
            "target_group_id": null
          }
        ],
        "discount_rate_on_display": 0,
        "final_price_on_sale": 149.9,
        "is_bundle": false,
        "is_fulfilled_by_h_b": false,
        "jet_delivery_cities": [],
        "listing_id": "cc0c5495-09f8-4bfc-b1e5-5e8ab75f1df3",
        "merchant_name": "Nestle",
        "metric_factor": null,
        "minimum_price": 119,
        "minimum_purchasable_quantity": 0,
        "pbs": 11.11,
        "pbs_alternatives": [
          {
            "pbs": 11.11,
            "version": "kaspi-online",
            "weight": 34
          },
          {
            "pbs": 7.110005,
            "version": "kaspi-online-v2",
            "weight": 33
          },
          {
            "pbs": 7.110005,
            "version": "kaspi-online-v3",
            "weight": 33
          }
        ],
        "pricing_source": null,
        "procurable": true,
        "shipping_profile_id": "36cbf0d7-696a-4f7e-bd3c-083ab57d8bd2",
        "warranty": {
          "period": 12,
          "type": "None"
        }
      }
    ],
    "variant_property": [],
    "video": [],
    "warranty": "12",
    "winner_freight": 0.06
  },
  "sku": "HBCV00000E7SNZ",
  "star": "",
  "sku_list": [
    "HBCV00000E7SNZ"
  ],
  "merchant_name": "Hepsiburada",
  "user_reviews": {
    "items_per_page": 5,
    "current_item_count": 5,
    "total_item_count": 981,
    "data": {
      "approved_user_content": {
        "approved_user_content_list": [
          {
            "id": "783ecdfc-f7f4-439a-ab91-be8bd0d06e8d",
            "customer": {
              "name": "Ç****",
              "surname": "A****",
              "gender": "",
              "birth_date": null,
              "is_influencer": false,
              "profile_privacy": 0,
              "profile_picture_url": null,
              "display_name": "Ç**********"
            },
            "product": {
              "sku": "HBCV00000E7SNZ",
              "name": "Gerber Organik Buğday ve Yulaflı Domates Havuç ve Soğanlı Bebek ve Küçük Çocuk Atıştırmalığı 35 gr",
              "brand": "Gerber",
              "image_url": "https://productimages.hepsiburada.net/s/308/424-600/110000300480512.jpg",
              "url": "https://www.hepsiburada.com/gerber-organik-bugday-ve-yulafli-domates-havuc-ve-soganli-bebek-ve-kucuk-cocuk-atistirmaligi-35-gr-p-HBCV00000E7SNZ",
              "variant_properties": null
            },
            "order": {
              "merchant_id": "b9991d26-242b-44e8-9047-d66684fadb25",
              "merchant_name": "ebebek",
              "merchant_url": "ebebek",
              "cargo_firm": "",
              "shipping_address_county": "",
              "shipping_address_city": "",
              "purchased_list_information": null
            },
            "review": {
              "content": "Kızım bu atıştırmalığa bayılıyor. Alerjik bir bebek olduğu için her şeyi veremiyoruz ama gerber organik içeriğe sahip olduğundan gönül rahatlığıyla verebiliyoruz."
            },
            "star": 5,
            "mould": null,
            "media": [
              {
                "url": "https://images.hepsiburada.net/usercontents/s/0/424-600/0ba10e1a-8b15-43a0-be95-5a443a9d95eb.jpg",
                "full_media_url": "https://images.hepsiburada.net/usercontents/usercontentimages_0/0ba10e1a-8b15-43a0-be95-5a443a9d95eb.jpg:webp",
                "media_text": null
              },
              {
                "url": "https://images.hepsiburada.net/usercontents/s/0/424-600/bad95b7c-aad3-4d86-8a99-21731bde9652.jpg",
                "full_media_url": "https://images.hepsiburada.net/usercontents/usercontentimages_0/bad95b7c-aad3-4d86-8a99-21731bde9652.jpg:webp",
                "media_text": null
              }
            ],
            "created_at": "2024-01-25T19:16:59.6044863+00:00",
            "is_purchase_verified": true,
            "display_customer_name": false,
            "report_count": 0,
            "platform": 5,
            "reactions": null,
            "firm": null,
            "content_type": 1,
            "feature_stars": [],
            "expert_status": null,
            "keywords": [],
            "explanation": null,
            "video": null,
            "content_updated_at": null
          },
          {
            "id": "c4b1e2e4-acb7-4bef-8626-4b8102aab2e2",
            "customer": {
              "name": "S****",
              "surname": "B****",
              "gender": "",
              "birth_date": null,
              "is_influencer": false,
              "profile_privacy": 0,
              "profile_picture_url": null,
              "display_name": "S***********"
            },
            "product": {
              "sku": "HBCV00000E7SNZ",
              "name": "Gerber Organik Buğday ve Yulaflı Domates Havuç ve Soğanlı Bebek ve Küçük Çocuk Atıştırmalığı 35 gr",
              "brand": "Gerber",
              "image_url": "https://productimages.hepsiburada.net/s/777/424-600/110000936769480.jpg",
              "url": "https://www.hepsiburada.com/gerber-organik-bugday-ve-yulafli-domates-havuc-ve-soganli-bebek-ve-kucuk-cocuk-atistirmaligi-35-gr-p-HBCV00000E7SNZ",
              "variant_properties": null
            },
            "order": {
              "merchant_id": "57ae07e4-7720-484b-9ec7-ca483c3e5fa3",
              "merchant_name": "CarrefourSA",
              "merchant_url": "carrefoursa",
              "cargo_firm": "",
              "shipping_address_county": "",
              "shipping_address_city": "",
              "purchased_list_information": null
            },
            "review": {
              "content": "Harika ürün, bebeğim 2-4 yaş arası sürekli keyifle tüketiyor, pratik, her ortamda paketi ile yanıbasımızda, keyifli bir atıstırmalık"
            },
            "star": 5,
            "mould": null,
            "media": null,
            "created_at": "2025-08-16T10:58:49.123521+00:00",
            "is_purchase_verified": true,
            "display_customer_name": false,
            "report_count": 0,
            "platform": 3,
            "reactions": null,
            "firm": null,
            "content_type": 1,
            "feature_stars": [],
            "expert_status": null,
            "keywords": [],
            "explanation": null,
            "video": null,
            "content_updated_at": null
          },
          {
            "id": "fc398a48-6125-42c2-9cea-14ccca1ecc9a",
            "customer": {
              "name": "F****",
              "surname": "Ş****",
              "gender": "",
              "birth_date": null,
              "is_influencer": false,
              "profile_privacy": 0,
              "profile_picture_url": null,
              "display_name": "F***************"
            },
            "product": {
              "sku": "HBCV00000E7SNZ",
              "name": "Gerber Organik Buğday ve Yulaflı Domates Havuç ve Soğanlı Bebek ve Küçük Çocuk Atıştırmalığı 35 gr",
              "brand": "Gerber",
              "image_url": "https://productimages.hepsiburada.net/s/777/424-600/110000936769480.jpg",
              "url": "https://www.hepsiburada.com/gerber-organik-bugday-ve-yulafli-domates-havuc-ve-soganli-bebek-ve-kucuk-cocuk-atistirmaligi-35-gr-p-HBCV00000E7SNZ",
              "variant_properties": null
            },
            "order": {
              "merchant_id": "fec17824-3154-477f-a4ea-e4655de1bb4f",
              "merchant_name": "Nestle",
              "merchant_url": "nestle",
              "cargo_firm": "",
              "shipping_address_county": "",
              "shipping_address_city": "",
              "purchased_list_information": null
            },
            "review": {
              "content": "16 aylık kızım bayılıyor bunun sayesinde sıcak bir kahve içebiliyorum"
            },
            "star": 5,
            "mould": null,
            "media": null,
            "created_at": "2025-04-03T13:16:23.1037478+00:00",
            "is_purchase_verified": true,
            "display_customer_name": false,
            "report_count": 0,
            "platform": 5,
            "reactions": null,
            "firm": null,
            "content_type": 1,
            "feature_stars": [],
            "expert_status": null,
            "keywords": [],
            "explanation": null,
            "video": null,
            "content_updated_at": null
          },
          {
            "id": "ae741407-1130-49dc-9fe9-e4fb9834a9c6",
            "customer": {
              "name": "S****",
              "surname": "T**",
              "gender": "",
              "birth_date": null,
              "is_influencer": false,
              "profile_privacy": 0,
              "profile_picture_url": null,
              "display_name": "s*********"
            },
            "product": {
              "sku": "HBCV00000E7SNZ",
              "name": "Gerber Organik Buğday ve Yulaflı Domates Havuç ve Soğanlı Bebek ve Küçük Çocuk Atıştırmalığı 35 gr",
              "brand": "Gerber",
              "image_url": "https://productimages.hepsiburada.net/s/777/424-600/110000936769480.jpg",
              "url": "https://www.hepsiburada.com/gerber-organik-bugday-ve-yulafli-domates-havuc-ve-soganli-bebek-ve-kucuk-cocuk-atistirmaligi-35-gr-p-HBCV00000E7SNZ",
              "variant_properties": null
            },
            "order": {
              "merchant_id": "fec17824-3154-477f-a4ea-e4655de1bb4f",
              "merchant_name": "Nestle",
              "merchant_url": "nestle",
              "cargo_firm": "",
              "shipping_address_county": "",
              "shipping_address_city": "",
              "purchased_list_information": null
            },
            "review": {
              "content": "TORUNUM ÇOK SEVİYOR"
            },
            "star": 5,
            "mould": null,
            "media": null,
            "created_at": "2025-06-03T19:01:02.8012773+00:00",
            "is_purchase_verified": true,
            "display_customer_name": false,
            "report_count": 0,
            "platform": 5,
            "reactions": null,
            "firm": null,
            "content_type": 1,
            "feature_stars": [],
            "expert_status": null,
            "keywords": [],
            "explanation": null,
            "video": null,
            "content_updated_at": null
          },
          {
            "id": "b48d6479-40fa-4c07-9535-1a538d75efef",
            "customer": {
              "name": "N****",
              "surname": "A****",
              "gender": "",
              "birth_date": null,
              "is_influencer": false,
              "profile_privacy": 0,
              "profile_picture_url": null,
              "display_name": "n**********"
            },
            "product": {
              "sku": "HBCV00000E7SNZ",
              "name": "Gerber Organik Buğday ve Yulaflı Domates Havuç ve Soğanlı Bebek ve Küçük Çocuk Atıştırmalığı 35 gr",
              "brand": "Gerber",
              "image_url": "https://productimages.hepsiburada.net/s/308/424-600/110000300480512.jpg",
              "url": "https://www.hepsiburada.com/gerber-organik-bugday-ve-yulafli-domates-havuc-ve-soganli-bebek-ve-kucuk-cocuk-atistirmaligi-35-gr-p-HBCV00000E7SNZ",
              "variant_properties": null
            },
            "order": {
              "merchant_id": "e750130c-d0ff-469f-8767-66a63af8ea0c",
              "merchant_name": "Hepsiburada",
              "merchant_url": "hepsiburada",
              "cargo_firm": "",
              "shipping_address_county": "",
              "shipping_address_city": "",
              "purchased_list_information": null
            },
            "review": {
              "content": "Bebeğim ilk denemesinde beğenmedi daha zonra severek yedi. Bence de tadı fena değil. Çıtır çıtır bişeyler atıştırmak isteyen bebelerle dışarıda kurtarıcı kit oluyor bu tarz şeyler."
            },
            "star": 5,
            "mould": null,
            "media": null,
            "created_at": "2024-12-05T23:16:40.1109056+00:00",
            "is_purchase_verified": true,
            "display_customer_name": false,
            "report_count": 0,
            "platform": 5,
            "reactions": null,
            "firm": null,
            "content_type": 1,
            "feature_stars": [],
            "expert_status": null,
            "keywords": [],
            "explanation": null,
            "video": null,
            "content_updated_at": null
          }
        ],
        "list_count": 981
      },
      "filter_data": {
        "merchants": [
          {
            "name": "Hepsiburada",
            "count": 563
          },
          {
            "name": "ebebek",
            "count": 305
          },
          {
            "name": "CarrefourSA",
            "count": 51
          },
          {
            "name": "Rossmann",
            "count": 14
          },
          {
            "name": "Happycomtr",
            "count": 11
          },
          {
            "name": "SaldosGıda",
            "count": 8
          },
          {
            "name": "yeşilreyon",
            "count": 6
          },
          {
            "name": "AsMer",
            "count": 4
          },
          {
            "name": "Aysukozmetik",
            "count": 4
          },
          {
            "name": "FaceDermo",
            "count": 3
          },
          {
            "name": "ONURMARKET",
            "count": 2
          },
          {
            "name": "Civil",
            "count": 2
          },
          {
            "name": "Rammar",
            "count": 2
          },
          {
            "name": "ELBRUZ",
            "count": 2
          },
          {
            "name": "NS-STORE",
            "count": 1
          },
          {
            "name": "TRENDY-AVM",
            "count": 1
          },
          {
            "name": "Neredeal",
            "count": 1
          },
          {
            "name": "hakan market",
            "count": 1
          }
        ],
        "star_counts": {
          "1": {
            "star": 1,
            "star_count": 21
          },
          "2": {
            "star": 2,
            "star_count": 13
          },
          "3": {
            "star": 3,
            "star_count": 33
          },
          "4": {
            "star": 4,
            "star_count": 78
          },
          "5": {
            "star": 5,
            "star_count": 836
          }
        },
        "keywords": []
      }
    },
    "summary": "",
    "links": {},
    "key_feature": []
  },
  "summary": {
    "average": 4.7,
    "user_content_count": 981,
    "details": {
      "1": {
        "star": 1,
        "star_count": 21,
        "star_percentage": 2
      },
      "2": {
        "star": 2,
        "star_count": 13,
        "star_percentage": 1
      },
      "3": {
        "star": 3,
        "star_count": 33,
        "star_percentage": 3
      },
      "4": {
        "star": 4,
        "star_count": 78,
        "star_percentage": 8
      },
      "5": {
        "star": 5,
        "star_count": 836,
        "star_percentage": 86
      }
    },
    "feature_star_averages": []
  },
  "product": {
    "brand": "Gerber",
    "catalog_name": "Oyuncak",
    "customer_review_count": 981,
    "customer_review_score": 4.7,
    "definition": {
      "display_name": "Bebek Maması",
      "id": 1067,
      "name": "Bebek Mamaları"
    },
    "fixed_url": null,
    "has_one_variant_for_sale": true,
    "main_category_id": 80381003,
    "product_id": "HBC00000E7SNY",
    "time_stamp": 638913701895705100,
    "url": "https://www.hepsiburada.com/gerber-organik-bugday-ve-yulafli-domates-havuc-ve-soganli-bebek-ve-kucuk-cocuk-atistirmaligi-35-gr-pm-HBC00000E7SNY",
    "variant_list": [
      {
        "barcode": [
          "7613287207326"
        ],
        "displayable_without_listing": false,
        "freight": 1,
        "manufacturer_code": null,
        "marketing_labels": [
          "Books & Hobbies",
          "Anne Bebek",
          "SFT-GOOD10"
        ],
        "media": [
          {
            "is_default": true,
            "link_format": "https://productimages.hepsiburada.net/s/777/424-600/110000936769480.jpg",
            "sort_id": 1
          },
          {
            "is_default": false,
            "link_format": "https://productimages.hepsiburada.net/s/777/424-600/110000936769481.jpg",
            "sort_id": 2
          },
          {
            "is_default": false,
            "link_format": "https://productimages.hepsiburada.net/s/777/424-600/110000936769482.jpg",
            "sort_id": 3
          },
          {
            "is_default": false,
            "link_format": "https://productimages.hepsiburada.net/s/777/424-600/110000936769483.jpg",
            "sort_id": 4
          },
          {
            "is_default": false,
            "link_format": "https://productimages.hepsiburada.net/s/777/424-600/110000936769484.jpg",
            "sort_id": 5
          },
          {
            "is_default": false,
            "link_format": "https://productimages.hepsiburada.net/s/777/424-600/110000936769485.jpg",
            "sort_id": 6
          },
          {
            "is_default": false,
            "link_format": "https://productimages.hepsiburada.net/s/777/424-600/110000936769486.jpg",
            "sort_id": 7
          },
          {
            "is_default": false,
            "link_format": "https://productimages.hepsiburada.net/s/777/424-600/110000936769487.jpg",
            "sort_id": 8
          }
        ],
        "name": "Gerber Organik Buğday ve Yulaflı Domates Havuç ve Soğanlı Bebek ve Küçük Çocuk Atıştırmalığı 35 gr",
        "quality_score": 75.14,
        "quality_status": "GOOD",
        "sku": "HBCV00000E7SNZ",
        "suspension_detail": null,
        "tax_vat_rate": 1,
        "url": "https://www.hepsiburada.com/gerber-organik-bugday-ve-yulafli-domates-havuc-ve-soganli-bebek-ve-kucuk-cocuk-atistirmaligi-35-gr-p-HBCV00000E7SNZ",
        "variant_listing": [
          {
            "ai_based_shipment_day": 1,
            "available_warehouses": [],
            "buybox_alternatives": [
              {
                "algorithm_name": "mdc_model_v2",
                "buybox_order": 3,
                "buybox_score": -3.0478647114285726
              }
            ],
            "buybox_order": 3,
            "buybox_score": -3.0478647114285726,
            "campaign_ids": [],
            "campaign_text": null,
            "campaigns": [
              {
                "award_quantity": 9999,
                "campaign_id": "40970402",
                "campaign_text": null,
                "condition_amount": "1000.00",
                "condition_quantity": null,
                "content_type": "CRMPartnership",
                "content_type_id": 6,
                "discount": {
                  "type": "Amount",
                  "value": "150.00"
                },
                "end_date_time": "2025-08-25T20:59:23+00:00",
                "epic_name": "PaymentTypeCampaign",
                "epic_name_id": 4,
                "is_active": true,
                "ordering": {
                  "advantage_group": 40,
                  "advantage_order": 150,
                  "campaign_group": 70
                },
                "payment_info": {
                  "payment_campaign_text": "Visa ile 150 TL indirim",
                  "payment_system_type_id": 1,
                  "payment_system_type_name": "Visa"
                },
                "start_date_time": "2025-08-19T07:00:23+00:00",
                "target_group_id": null
              }
            ],
            "discount_rate_on_display": 9,
            "final_price_on_sale": 164.9,
            "is_bundle": false,
            "is_fulfilled_by_h_b": false,
            "jet_delivery_cities": [],
            "listing_id": "7efc9a02-429e-4c34-be47-2e0eeac5d267",
            "merchant_name": "Ambar Express",
            "metric_factor": null,
            "minimum_price": 181.9,
            "minimum_purchasable_quantity": 0,
            "pbs": 11.15,
            "pbs_alternatives": [
              {
                "pbs": 11.15,
                "version": "kaspi-online",
                "weight": 34
              },
              {
                "pbs": 7.150005,
                "version": "kaspi-online-v2",
                "weight": 33
              },
              {
                "pbs": 7.150005,
                "version": "kaspi-online-v3",
                "weight": 33
              }
            ],
            "pricing_source": null,
            "procurable": true,
            "shipping_profile_id": "e3a67c97-e427-11ed-99e1-2e7e2619412f",
            "warranty": {
              "period": 12,
              "type": "None"
            }
          },
          {
            "ai_based_shipment_day": null,
            "available_warehouses": [
              "0041",
              "HB35"
            ],
            "buybox_alternatives": [
              {
                "algorithm_name": "mdc_model_v2",
                "buybox_order": 1,
                "buybox_score": 4.529333766666667
              }
            ],
            "buybox_order": 1,
            "buybox_score": 4.529333766666667,
            "campaign_ids": [],
            "campaign_text": "3 Al 2 Öde",
            "campaigns": [
              {
                "award_quantity": 1,
                "campaign_id": "39444790",
                "campaign_text": "3 Al 2 Öde",
                "condition_amount": "0",
                "condition_quantity": 3,
                "content_type": "CategoryCampaign",
                "content_type_id": 3,
                "discount": {
                  "type": "Rate",
                  "value": "100.0"
                },
                "end_date_time": "2025-11-01T09:00:00+00:00",
                "epic_name": "CartCampaign",
                "epic_name_id": 23,
                "is_active": true,
                "ordering": {
                  "advantage_group": 10,
                  "advantage_order": 100000,
                  "campaign_group": 9
                },
                "payment_info": {
                  "payment_campaign_text": "",
                  "payment_system_type_id": 0,
                  "payment_system_type_name": ""
                },
                "start_date_time": "2025-07-22T06:30:00+00:00",
                "target_group_id": null
              },
              {
                "award_quantity": 9999,
                "campaign_id": "40970402",
                "campaign_text": null,
                "condition_amount": "1000.00",
                "condition_quantity": null,
                "content_type": "CRMPartnership",
                "content_type_id": 6,
                "discount": {
                  "type": "Amount",
                  "value": "150.00"
                },
                "end_date_time": "2025-08-25T20:59:23+00:00",
                "epic_name": "PaymentTypeCampaign",
                "epic_name_id": 4,
                "is_active": true,
                "ordering": {
                  "advantage_group": 40,
                  "advantage_order": 150,
                  "campaign_group": 70
                },
                "payment_info": {
                  "payment_campaign_text": "Visa ile 150 TL indirim",
                  "payment_system_type_id": 1,
                  "payment_system_type_name": "Visa"
                },
                "start_date_time": "2025-08-19T07:00:23+00:00",
                "target_group_id": null
              }
            ],
            "discount_rate_on_display": 0,
            "final_price_on_sale": 119,
            "is_bundle": false,
            "is_fulfilled_by_h_b": false,
            "jet_delivery_cities": [],
            "listing_id": "9cb361e5-5125-4280-935f-83d66b3937a5",
            "merchant_name": "Hepsiburada",
            "metric_factor": null,
            "minimum_price": 79.34,
            "minimum_purchasable_quantity": 0,
            "pbs": 11.5,
            "pbs_alternatives": [
              {
                "pbs": 11.5,
                "version": "kaspi-online",
                "weight": 34
              },
              {
                "pbs": 7.500005,
                "version": "kaspi-online-v2",
                "weight": 33
              },
              {
                "pbs": 7.500005,
                "version": "kaspi-online-v3",
                "weight": 33
              }
            ],
            "pricing_source": null,
            "procurable": true,
            "shipping_profile_id": "78dd1f87-f102-4cd8-a17b-c162dc12f083",
            "warranty": {
              "period": 12,
              "type": "None"
            }
          },
          {
            "ai_based_shipment_day": 2,
            "available_warehouses": [],
            "buybox_alternatives": [
              {
                "algorithm_name": "mdc_model_v2",
                "buybox_order": 2,
                "buybox_score": -1.3773033652100843
              }
            ],
            "buybox_order": 2,
            "buybox_score": -1.3773033652100843,
            "campaign_ids": [],
            "campaign_text": null,
            "campaigns": [
              {
                "award_quantity": 9999,
                "campaign_id": "40970402",
                "campaign_text": null,
                "condition_amount": "1000.00",
                "condition_quantity": null,
                "content_type": "CRMPartnership",
                "content_type_id": 6,
                "discount": {
                  "type": "Amount",
                  "value": "150.00"
                },
                "end_date_time": "2025-08-25T20:59:23+00:00",
                "epic_name": "PaymentTypeCampaign",
                "epic_name_id": 4,
                "is_active": true,
                "ordering": {
                  "advantage_group": 40,
                  "advantage_order": 150,
                  "campaign_group": 70
                },
                "payment_info": {
                  "payment_campaign_text": "Visa ile 150 TL indirim",
                  "payment_system_type_id": 1,
                  "payment_system_type_name": "Visa"
                },
                "start_date_time": "2025-08-19T07:00:23+00:00",
                "target_group_id": null
              }
            ],
            "discount_rate_on_display": 0,
            "final_price_on_sale": 149.9,
            "is_bundle": false,
            "is_fulfilled_by_h_b": false,
            "jet_delivery_cities": [],
            "listing_id": "cc0c5495-09f8-4bfc-b1e5-5e8ab75f1df3",
            "merchant_name": "Nestle",
            "metric_factor": null,
            "minimum_price": 119,
            "minimum_purchasable_quantity": 0,
            "pbs": 11.11,
            "pbs_alternatives": [
              {
                "pbs": 11.11,
                "version": "kaspi-online",
                "weight": 34
              },
              {
                "pbs": 7.110005,
                "version": "kaspi-online-v2",
                "weight": 33
              },
              {
                "pbs": 7.110005,
                "version": "kaspi-online-v3",
                "weight": 33
              }
            ],
            "pricing_source": null,
            "procurable": true,
            "shipping_profile_id": "36cbf0d7-696a-4f7e-bd3c-083ab57d8bd2",
            "warranty": {
              "period": 12,
              "type": "None"
            }
          }
        ],
        "variant_property": [],
        "video": [],
        "warranty": "12",
        "winner_freight": 0.06
      }
    ]
  },
  "add_to_cart": {
    "is_available": true,
    "sku": "HBCV00000E7SNZ",
    "catalog_name": "Oyuncak",
    "product_id": "HBC00000E7SNY",
    "listing_id": "9cb361e5-5125-4280-935f-83d66b3937a5",
    "checkout_type": "4",
    "listing_final_price_on_sale": 119
  },
  "sku_variant_list": [
    {
      "sku": "HBCV00000E7SNZ",
      "variant_property": []
    }
  ]
}, // ... Many other product details
]
```

The scraper returns comprehensive product data in structured format:

**Core Data Fields:**

- **Key Features**: *Primary product highlights and selling points extracted from product descriptions*
- **Base URL**: *Clean product URL without tracking parameters*
- **Base URL Host and Path**: *Domain and path structure for URL analysis*
- **Base URL Query Params**: *Query parameters for tracking product variants and sources*
- **Selected Variant**: *Currently displayed product variant (size, color, model)*
- **SKU**: *Unique product identifier used by Hepsiburada*
- **Star Rating**: *Average customer rating (1-5 stars) with decimal precision*
- **SKU List**: *All available product variants and their identifiers*
- **Merchant Name**: *Seller information (official Hepsiburada or third-party merchant)*
- **User Reviews**: *Customer review count and recent review excerpts*
- **Summary**: *Product description and key specifications*
- **Product Details**: *Complete product information including technical specifications*
- **Add To Cart**: *Availability status and purchase options*
- **SKU Variant List**: *Comprehensive list of all product variations with individual SKUs*

**Sample Output Structure:**

```
{
  "sku": "HBCV00000E7SNZ",
  "product_name": "Gerber Organik Buğday ve Yulaflı...",
  "star_rating": 4.7,
  "merchant_name": "Hepsiburada",
  "key_features": ["Organic ingredients", "35g package"],
  "user_reviews": 127,
  "availability": "In Stock"
}
```

## Usage Guide

**Step-by-Step Process:**

1. **Prepare Product URLs**: Collect Hepsiburada product page URLs you want to scrape
2. **Configure Input**: Set appropriate retry limits and proxy settings for your region
3. **Execute Scraper**: Run the scraper with your URL list
4. **Process Results**: Analyze extracted data for insights and business intelligence

**Best Practices:**

- Use residential proxies to minimize blocking risk
- Implement reasonable delays between requests (scraper handles this automatically)
- Monitor for CAPTCHA challenges and adjust proxy rotation if needed
- Validate extracted data against manual samples for accuracy

**Common Issues and Solutions:**

- **Access Denied Errors**: Increase proxy rotation or switch proxy countries
- **Missing Data Fields**: Some products may have limited information; this is normal
- **Rate Limiting**: Reduce batch sizes and increase delays between requests

## Business Benefits and Applications

**Time Efficiency**: Automated data collection saves hundreds of hours compared to manual research, enabling teams to focus on analysis rather than data gathering.

**Real-World Applications:**

- **Competitive Pricing**: Monitor competitor prices and adjust your pricing strategy accordingly
- **Market Research**: Identify trending products and consumer preferences in the Turkish market
- **Inventory Planning**: Track product availability and stock levels across different merchants
- **Review Analysis**: Analyze customer feedback to improve product offerings
- **SEO Research**: Study successful product listings to optimize your own product pages

**Business Value**: Access to comprehensive marketplace data enables data-driven decision making, improved competitive positioning, and better understanding of market dynamics in Turkey's growing e-commerce sector.

## Conclusion

The Hepsiburada Product Scraper provides businesses with essential access to one of Turkey's most important e-commerce datasets. With comprehensive data extraction capabilities, robust proxy support, and detailed product information, this tool empowers businesses to make informed decisions in the competitive Turkish marketplace. Whether you're conducting market research, monitoring competitors, or analyzing consumer trends, this scraper delivers the reliable data you need for success.

Start leveraging Hepsiburada's extensive product data today to gain competitive advantages in Turkey's dynamic e-commerce landscape.

# Related Actors

- [**Hepsiburada Product Search Scraper**](https://apify.com/ecomscrape/hepsiburada-product-search-scraper): A specialized data extraction solution engineered to harvest comprehensive product information from Hepsiburada's marketplace.

# Your feedback

We are always working to improve Actors' performance. So, if you have any technical feedback about Hepsiburada Product Details Scraper or simply found a bug, please create an issue on the Actor's Issues tab in Apify Console.