# naerin

if(/\.(jpe?g|png|gif)$/i.test(result.source_filename)) {
	temp_code += '<img src="' + result.download_url + '" alt="' + result.source_filename + '" editor_component="image_link" data-file-srl="' + result.file_srl + '" />';
	if (opt.autoinsertImage === 'paragraph') {
		_getCkeInstance(settings.formData.editor_sequence).insertHtml("<p>" + temp_code + "</p>\n", "unfiltered_html");
	} else if (opt.autoinsertImage === 'inline') {
		_getCkeInstance(settings.formData.editor_sequence).insertHtml(temp_code, "unfiltered_html");
	}
}


https://github.com/user-attachments/assets/b8e00dc4-42ae-4741-a0f0-e7bd6d839678

else if(/\.(mp4|webm)$/i.test(result.source_filename)) {
	temp_code += '<style>video::-internal-media-controls-download-button {display:none;}video::-webkit-media-controls {overflow: hidden !important }video::-webkit-media-controls-enclosure {width: calc(100% + 32px);margin-left: auto;}</style><video src="' + result.download_url + '" width="100%" height="360" controls>비디오 ?</video>';
	if (opt.autoinsertImage === 'paragraph') {
		_getCkeInstance(settings.formData.editor_sequence).insertHtml("<p>" + temp_code + "</p>\n", "unfiltered_html");
	} else if (opt.autoinsertImage === 'inline') {
		_getCkeInstance(settings.formData.editor_sequence).insertHtml(temp_code, "unfiltered_html");
	}
}
