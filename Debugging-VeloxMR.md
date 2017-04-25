For a maximum and accurate error messages consider this _preproccesor defines_:

    sh ../configure ...All your settings... CPPFLAGS="-DBOOST_USE_VALGRIND -DMALLOC_CHECK_=3 -DBOOST_ASIO_ENABLE_HANDLER_TRACKING"

Launch VeloxMR in this fashion:

    eclipsed all_but "your node"
    ssh "your node"
    gdb eclipse_node # or valgrind eclipse_node