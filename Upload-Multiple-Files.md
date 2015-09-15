here's an example class to show you how to upload Multiple Files in Panada. First you need a helper method to rearrange original array from $_FILES to become more accessible via Panada upload library.

```php
<?php
namespace Controllers;

class Files extends MAbstract
{    
    /**
    * @link http://php.net/manual/en/features.file-upload.multiple.php#53240
    */
    private function reArrayFiles(&$file_post)
    {
        $file_ary = [];
        $file_count = count($file_post['name']);
        $file_keys = array_keys($file_post);
    
        for ($i=0; $i<$file_count; $i++) {
            foreach ($file_keys as $key) {
                $file_ary[$i][$key] = $file_post[$key][$i];
            }
        }
    
        return $file_ary;
    }
    
    public function addAttachments()
    {
        $this->upload = new \Resources\Upload;
        
        $this->upload->setOption([
            'folderLocation' => 'uploaded/files',
		    'autoRename' => false,
		    'autoCreateFolder' => true,
		    'maximumSize' => 10000000,
        ])
	    ->setErrorMessage([
		    10 => 'Folder tidak tersedia.',
		    3 => 'File yang anda upload terlalu besar.'
		]
	    );
        
        $attachments = $this->reArrayFiles($_FILES['addAttachments']);
        
        foreach($attachments as $attachment) {
	    
            if($this->upload->now($attachment)) {
                $file = $this->upload->getFileInfo();
                print_r(file);
            }
            else {
                $file = $this->upload->getError('message');
            }
        }
    }
}
``` 