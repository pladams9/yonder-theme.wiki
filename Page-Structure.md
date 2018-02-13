## Document Outline

This is the general outline of each page. This should be the same for all pages with variations happening at lower levels (generally in `#page-content` as the other areas are programmatic).

* `<body>`
  * `#page-wrapper`
   * `#page-header`
      * `#header-content`
      * `#primary-menu-area`
    * `#page-middle`
      * `#secondary-menu-area`
      * `#page-content`
      * `#page-sidebar` (depending on template)
    * `#page-footer`
      * `#footer-content`

## Stripped Page Template

Ever template should be a variation on this. This includes WordPress tags that are always present.

    <html>
    <head>
      <title></title>
    
      <?php wp_head(); ?>
    </head>
    
    <body <?php body_class(); ?>>
      <div id="page-wrapper">
        <header id="page-header">
          <div id="header-content">
          </div> <!-- #header-content -->
          
          <div id="primary-menu-area">
            <?php
            wp_nav_menu( array(
              'theme_location' => 'primary-menu',
              'container_class' => 'primary-menu'
            ));
            ?>
          </div> <!-- #primary-menu-area -->
        </header> <!-- #page-header -->
        
        <div id="page-middle">
          <div id="secondary-menu-area">
            <?php
            wp_nav_menu( array(
              'theme_location' => 'secondary-menu',
              'container_class' => 'secondary-menu'
            ));
            ?>
          </div> <!-- #secondary-menu-area -->
          
          <main id="page-content">
          </main> <!-- #page-content -->
          
          <aside id="page-sidebar">
            <?php dynamic_sidebar( 'sidebar-widgets' ); ?>
          </aside> <!-- #page-sidebar -->
        </div> <!-- #page-middle -->
        
        <footer id="page-footer">
          <div id="footer-content">
          </div> <!-- #footer-content -->
        </footer> <!-- #page-footer -->
      </div> <!-- #page-wrapper -->

      <?php wp_footer(); ?>
    </body>
    </html>