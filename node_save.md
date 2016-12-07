
            $node = new stdClass();
            $node->title = "start,".$one_node['uuid'].",".$one_node['name'];
            $node->type = "kaleo_save";
            node_object_prepare($node);
            $node->language = LANGUAGE_NONE;
            node_save($node);